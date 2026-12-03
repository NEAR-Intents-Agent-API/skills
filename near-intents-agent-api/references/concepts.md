# Concepts

## The problem it solves

An AI agent that pays, swaps or withdraws needs money it can move without asking a human each
time, but the human must stay in control and the integrating app must not hold the owner's key.
The API splits that into three roles:

- **Owner** — the human who owns the funds. Their wallet signs the account's rules and every
  change to them. The API and the partner never hold the owner's key.
- **Agent account** — one wallet on NEAR Intents per agent, run by the wallet provider
  (a TEE-backed signer). Funds sit there. It moves money only inside the owner-signed
  policy.
- **Partner** — your backend. It holds the partner API key, prepares owner actions, stores grant
  tokens and calls executions for its agents.

## Account, policy, grant

```
agent account (1 per agent)
├── owner         one wallet: NEAR account | EVM key | passkey   (fixed at creation)
├── policy        ONE complete, owner-signed rulebook: WHAT may happen
│   actions, assets, limits, destinations, USD budget, limit-order price bound, timelock, approval, frozen
└── grants        0..50 live grants: WHO may act
    each = { grant_id, label, expires_at, credential_type, credential }
           token: sha256(ngt_ token), held by the partner; oidc / public_key: a workload identity or key
```

- **Policy = what.** Shared by every grant. Turning on `withdraw` or adding a destination is one
  owner signature and every grant can use it immediately. There are no per-grant limits; all
  grants draw on the same limits and USD budget.
- **Grant = who.** A credential for one session, assistant, bot or device: a bearer token (`ngt_…`), or
  a federated workload identity or key (`ngs_…` session / `X-Grant-Proof`, for CI and cloud workloads:
  [workload-identity.md](workload-identity.md)). It carries identity and expiry only. Revoke it to cut off that one actor.
- **Freeze** stops everyone (policy `frozen: true`) and takes effect at once. It refuses new
  requests; it does not recall a `sign-intent` payload already signed, which stays publishable until
  its deadline ([sign-intent.md](sign-intent.md)). It also makes the API cancel the agent's open limit
  orders ([limit-orders.md](limit-orders.md)).

When an execution is refused, the error code names what refused it and `layer` whose rule it was
(`grant`, `policy`, `budget`, `balance`, …); only that layer can lift it:

| Code | Layer | Who fixes it |
|---|---|---|
| `agent_grant_required` | grant (missing, revoked, expired, wrong agent) | issue a grant / use the right token |
| `wallet_frozen` | policy `frozen` (a frozen account whose policy also denies the action answers `policy_action_denied`) | owner `agent_unfreeze` |
| `policy_action_denied` | policy `actions` / `confidential` | owner `policy_update` |
| `public_balance_exit_only` | request (`confidential: false` on swap, limit order, transfer or deposit; any unshield) | never retry; omit `confidential`; shield leftover public funds or withdraw them with `confidential: false` |
| `policy_destination_denied` | policy `destinations` | owner `policy_update` |
| `spend_budget_exceeded` | policy `budget` (USD, shared, per day/week/month) | owner raises cap, or wait until `resets_at` (when the period ends and the whole cap is back) |
| `policy_limit_exceeded`, `policy_action_limit_exceeded` | policy `limits` (hourly/daily/monthly) / `max_actions_per_hour`, counted by the API | owner raises the limit, or wait for the window |
| `policy_price_deviation_exceeded` | policy `limit_order.max_deviation_bps` (limit order priced too far from the market) | price closer to the market, or owner `policy_update` |
| `market_price_unavailable` | policy `limit_order`: no fresh USD price for either asset | send again once `GET /v1/tokens` prices both |
| `policy_usage_unavailable` | earlier actions the API has no per-asset count for | wait until they leave the window, or the operator reconciles them |
| `policy_schedule_denied` | policy `schedule` (owner's weekly hours) | submit again at `meta.available_at`, or owner changes `schedule` |
| `policy_denied` | provider-enforced policy (assets, per-asset limits, rate, …) | owner `policy_update` |
| `policy_not_ready` | latest policy not yet in force | wait for the pending policy intent |

A bigger USD budget never lifts a per-asset limit and a new grant never lifts a policy rule. A
budget or limit refusal of an execution that runs now is a plain refusal: no operation, no `FAILED` status, no
charge. A `FAILED` row is recorded only when a request loses a concurrent race, or a timelocked one is released over budget or a limit.

`dry: true` swap quotes, limit-order previews and withdrawal previews are never refused by the account's rules (action,
destination, assets, schedule, USD budget, per-asset limits, `max_actions_per_hour`) or by the
balance (`insufficient_balance`). Each one the live
request would fail comes back in
`warnings` under the code that request would get; only the live request is refused. An unlisted
asset or an invalid recipient (`unsupported_token`, `invalid_address`) refuses the quote itself, before
any provider call. A warning-free
answer is a snapshot, not a guarantee: other work can use the budget first. A frozen account gets no
quote: it is refused with `wallet_frozen`, as an archived or deleted one is with `agent_archived` or
`agent_deleted`.

## Who enforces what

| Policy field | Enforced by | Changing only these needs |
|---|---|---|
| `destinations`, `budget`, `timelock_ms`, `schedule`, `limit_order` (its `max_deviation_bps`) | the API, before dispatch | one **off-chain** signature (`nep413`/`eip712`/`webauthn`), no transaction |
| `limits` over a window, `max_actions_per_hour` | **both**: the API counts them at dispatch, the provider checks them again | one **on-chain** signature, as below |
| `frozen`, `actions` (adding or removing `limit_order` too), `confidential`, `owner_approval`, `assets`, `limits`, `max_actions_per_hour` | the wallet provider, on chain | one **on-chain** signature (`nep366` for NEAR owners; EVM/passkey sign `eip712`/`webauthn` and the API sponsors the call) |

The API picks which, based on what changed; you just sign whatever `intent.standard` says.
A policy is in force only when `GET …/policy` shows `status: "APPLIED"` and
`provider_policy_synced: true`.

## Two kinds of writes

| | Owner intents | Executions |
|---|---|---|
| Endpoints | `POST /v1/generate-intent` → wallet signs → `POST /v1/submit-intent` | `POST /v1/agents/{id}/<action>` (swap, limit-orders, withdraw, transfer, shield, deposit) |
| Authorized by | owner's signature on that exact payload | `X-Grant-Token` + the policy (deposit: API key only) |
| Ids | `intent_…` | `op_…` |
| Retry safety | resubmitting the same signature is idempotent | `Idempotency-Key` |

Both return a `correlation_id`; `GET /v1/status?correlation_id=` reads either.

## Execution pipeline

1. **Authorize** — grant live, not frozen, action/asset/limits/destination/budget allowed, and
   the `schedule` open at the moment it would run (now + `timelock_ms`).
   Refusal = error response, nothing recorded. A limit order's price is also judged against the
   market here.
2. **Wait** — `timelock_ms > 0` → `QUEUED` until `execute_after` (owner may `execution_cancel`).
   `owner_approval` → `PENDING_APPROVAL` until the owner's `approval_vote`. An `approve`
   re-runs step 1 (grant live, not frozen, destination allowed; not the schedule) before the
   release and refuses the vote when it fails; a `reject` releases the budget charge, but one cast within a block or two of a policy change
   can leave the request pending: if the vote's `details.repeat_required` is `true`, sign another
   `reject`. A release
   outside the `schedule` fails the operation; nothing is sent. A limit order's price is judged
   again at each release, a timelock's or an owner approval's. If the market price is briefly
   unavailable when a timelocked order is released, the API retries it later instead of failing it.
3. **Dispatch commit** — the `schedule` is checked once more, then `dispatch_committed_at` is
   set and the request goes to the provider.
   From here, revoking the grant/key or freezing does **not** stop this operation.
4. **Settle** — `PROCESSING` → `SUCCESS` | `REFUNDED` | `FAILED`, or `UNCERTAIN` /
   `NEEDS_REVIEW` when the outcome cannot be proven. A bridge leg waiting on 1Click is still
   `PROCESSING`; `PENDING_DEPOSIT` is only for deposits.

## Owners

- **NEAR**: the named account (`alice.near`), not one key: any live **FullAccess** key of it signs every
  owner action, so a key added later signs too and a deleted one stops. `public_key` is optional and
  informational. A function-call key is refused. Signs `nep366` (on-chain changes, gasless: the API's
  sponsor pays) and `nep413` (off-chain). An agent created before this keeps its original key as the
  only approval voter at the wallet provider until the next on-chain policy write, signed by that key.
- **EVM**: any secp256k1 EOA (MetaMask, Rabby, a KMS key). The API derives a deterministic NEAR
  account from the public key and deploys it on first use, sponsored. Signs `eip712`. No
  EIP-1271 contract wallets. **Off by default for new agents** while the EVM wallet build is a
  pre-release: a deployment without it answers `owner_type_unsupported` and leaves `evm` out of
  `supported_owner_types` on `GET /v1/network`. Existing EVM-owned agents keep working.
- **Passkey**: WebAuthn ES256 credential; also gets a derived NEAR account. Signs `webauthn` in
  the browser only.

The owner is fixed for the account's life: no recovery, no transfer of ownership (a NEAR owner
rotates keys on its own account). Pick the owner type deliberately. Every owner type can use
`owner_approval` and vote with `approval_vote`; EVM and passkey votes are confirmed by the owner's `0s` wallet.

## Money and assets

- Assets are NEAR Intents assets identified by `asset_id` (`nep141:…`, `nep245:…`) from
  `GET /v1/tokens`. Balances are per asset inside the agent's NEAR Intents account.
- The agent's account is its **confidential** balance, on `intents.far`, off the public NEAR
  chain (requires policy `confidential: true`). Swap, limit order, transfer, withdraw and deposit
  use it by default; `confidential: false` is refused with `public_balance_exit_only` on all of
  them but `withdraw`. The **public** balance is legacy and can only be emptied: `shield` moves it
  into the confidential balance, a `withdraw` with `confidential: false` pays it out, and
  `unshield` is refused for every request. Balances read confidential unless `source=public`.
  Confidential is access control, not cryptography: FAR's operators and Defuse can read it and
  give others access, solvers see each intent, and shields and cross-chain moves stay visible on
  public chains. Never tell a user it is anonymous or hidden from everyone.
- **Deposits** come in through 1Click deposit addresses on any supported chain, or directly on
  NEAR. A deposit address credits the confidential balance and never needs a grant.
- **Withdrawals** leave NEAR Intents to an external chain address. **Transfers** go to another
  NEAR Intents account (no bridge).
- Swaps and withdrawals route through 1Click; `dry: true` returns its quote with `spend`, `fee` and
  `warnings`, which lists any rule or check the live request would fail.
- A **limit order** rests on the order book instead of filling at once; it is funded in full when
  placed and is covered in [limit-orders.md](limit-orders.md).
- Each USD cap resets in full at the end of its period, counted from when the owner turned it on;
  moving funds to your own account on another chain or venue (your Hyperliquid or Polymarket
  address) counts like any withdrawal, and a deposit back does not credit it.

## Lifecycle states

`AgentView.status`: `PENDING` (created, not yet signed) → `ACTIVE`; `ARCHIVED` (hidden, nothing
changes on chain); `DELETED`; `ABANDONED` (creation expired or failed, never usable).

## Cooldowns

- Ordinary policy change: next one allowed 5 minutes after the last (per agent) →
  `policy_change_throttled` (429, `meta.available_at`). Creating the account does not start it.
- Pure `agent_freeze` is never throttled (it is the emergency brake).
- `agent_unfreeze` has its own cooldown: an unfreeze is allowed 5 minutes after the previous
  unfreeze → `agent_unfreeze_throttled`. So a freeze right after an unfreeze can leave the
  account frozen for up to 5 minutes; check before freezing in tests and demos.
- `GET /v1/agents/{id}` → `cooldowns.policy_change_available_at` / `unfreeze_available_at` tell
  you before you ask the owner to sign.
