# Errors

Every error is a JSON:API document:

```json
{
  "errors": [{
    "status": "409",
    "code": "policy_revision_conflict",
    "layer": "policy",
    "title": "Policy revision conflict",
    "detail": "The policy changed since you read it. Read GET /agents/{agent_id}/policy and generate again with its revision.",
    "source": { "pointer": "/expected_revision" },
    "meta": { "retryable": false, "available_at": "2026-10-07T10:10:00Z" }
  }],
  "meta": { "request_id": "…" }
}
```

- Branch on `errors[0].code`. `title`/`detail` are for humans and may change.
- `errors[0].layer` (SDK 0.7: `error.layer`) says whose rule refused: see [Layers](#layers) for what to do in each.
- Validation failures (`400 validation_failed`) return **one entry per field** with
  `source.pointer`; show all of them.
- `meta.retryable: true` → the same request (same idempotency key and body) can succeed after
  `Retry-After`. Server failures carry it too: they may have taken effect, so only the same key is
  safe. Absent → repeating will not help now. It says **nothing** about whether an earlier
  attempt took effect; a new key is allowed only after a proven refusal (retry rule 4). Never
  decide from `detail`.
- `meta.available_at` → when a cooldown/quota/throttle lifts. 429/503 also send `Retry-After`.
- `meta.min_amount` → on `amount_too_low`, when the provider states the route minimum as a
  whole number: that minimum in atomic units of the asset sent. Quote at least that. Absent → the
  provider gave no number; quote a larger amount. A refusal recorded on an operation keeps it as
  `details.min_amount`. On a limit order the API's own 0.1 USD check states it for a `sell` only
  (`quantity` is what a sell spends; a buy's `quantity` is the other asset). On
  `custody_native_balance_required` it is what the call costs, in yoctoNEAR.
- `meta.available_amount` (SDK 0.7: `error.availableAmount`) → on `insufficient_balance` only, when known: what the balance can still
  spend, in atomic units (the balances route's `available_raw`). Send at most that, or fund. On
  `custody_native_balance_required` it is what the agent's own NEAR account holds, in yoctoNEAR; a
  failed operation keeps it as `details.available_amount`.
- `meta.quoted_min_amount_out` / `meta.quoted_amount_in` → on `below_min_amount_out` /
  `above_max_amount_in`, when the provider states it: the fresh quote's guaranteed output or required
  input in atomic units. A gap of a few units is drift, a large one a real price move. A refusal
  recorded on an operation keeps them as `details.quoted_min_amount_out` / `details.quoted_amount_in`.
- Unknown code → fall back to its `layer` and the HTTP status class. Always log `meta.request_id`.

## Layers

| `layer` | Whose rule | Your move |
|---|---|---|
| `request` | the request: shape, ids, assets, addresses, amount minimums, idempotency, resource state | fix the request; repeating it unchanged won't help |
| `auth` | API key, owner signature, nonce, intent, a federated grant's subject token or proof | fix the credential, or regenerate and re-sign the intent; for a subject token or proof, get a fresh one |
| `grant` | the grant that admits the agent's calls | use a live grant's token, or issue one |
| `policy` | the account policy and its state (actions, assets, destinations, schedule, limits, freeze, archive) | ask the owner (`policy_update`, `agent_unfreeze`), or wait for the schedule/window |
| `budget` | the shared USD budget and its price | ask the owner to raise a cap, or wait until `resets_at`; for `spend_price_unavailable` wait for a price |
| `balance` | the agent's balance | fund the agent, or send a smaller amount (`meta.available_amount`) |
| `provider` | custody provider, 1Click, routing | `meta.retryable` → same request, same key, after `Retry-After`; else change the pair/amount, or wait; nothing was sent |
| `api` | this service: internal, database, sponsor, RPC, quotas, rate limits | `meta.retryable` → same request, same key, after `Retry-After`; else try later and give support the `request_id` |

## Decision table

| Code | Layer | HTTP | What to do |
|---|---|---|---|
| **Auth & request** | | | |
| `invalid_api_key` | `auth` | 401 | unknown, invalid, expired or revoked key, stray whitespace, or a base URL from a different deployment; the detail names the partner portal; fix config, don't retry |
| `api_key_retired` | `auth` | 401 | a key created before the partner portal; create a new key in the portal and deploy it; never retry |
| `key_verification_unavailable` | `api` | 503 | the portal could not confirm a key it has not answered for before; retry the same request shortly (same key) |
| `validation_failed` | `request` | 400 | fix the fields in `source.pointer` (also: an amount that moves funds is `0` or not digits only, `amount` and `amount_out` both or neither, `max_amount_in` without `amount_out`, `min_amount_out` with `amount_out`, a `memo` on a withdrawal, `amount_out` or `min_amount_out` on a public-balance withdrawal to chain `near`, a swap's two assets are the same, a native `sign-transaction` body is not one transaction) |
| `invalid_json`, `invalid_cursor` | `request` | 400 | fix the request |
| `idempotency_key_required` | `request` | 400 | add `Idempotency-Key` |
| `idempotency_conflict` | `request` | 409 | same key used with a different body; resend original body or use a new key for a genuinely new request |
| `rate_limited` | `api` | 429 | wait `Retry-After`, retry the same request. Every attempt counts against its key, refused ones too, so a retry loop keeps its own key limited; only attempts within the key's allowance count against the tenant |
| `database_busy` | `api` | 503 | retryable; may have taken effect → retry with the **same** idempotency key, never a new one |
| `transparency_unavailable` | `api` | 503 | the audit log did not confirm the request in time (a dispatch that can spend the agent's funds, an approving vote, a deletion), so its result was withheld; retryable, may have taken effect → retry with the **same** idempotency key (same signed intent for a vote or deletion), never a new one |
| **Refusals (layer named; only that layer can lift it)** | | | |
| `agent_grant_required` | `grant` | 403 | missing/revoked/expired/foreign grant → issue a grant or use the right token. At the exchange: the token verified but no live grant accepts its claims and audience → ask the owner. An `ngs_` session that ended (expiry, revoke) reads like any unknown token: drop the session and exchange afresh on the next call (do not auto-retry the refused call), and if that fails too, ask the owner |
| `policy_action_denied` | `policy` | 403 | action not in policy, or a stored policy with `confidential` off (shield, deposit) → owner `policy_update` |
| `policy_transaction_limit_exceeded` | `policy` | 403 | amount above `limits.per_transaction` for the asset it spends (native NEAR and wNEAR share one cap). Plain refusal, nothing recorded → send less, or owner raises it |
| `policy_destination_denied` | `policy` | 403 | address not allowed → owner adds it to `destinations`. Native NEAR a `native/near/transfer` sends, or a `native/near/call` attaches as deposit, is judged as a `withdraw` on chain `near`; a `solana/sign-transfer` recipient as a `withdraw` on chain `sol`. For `evm|solana/sign-intent` it is judged by `sign_intent` instead: **read `detail`** (unlisted receiver or withdrawal address → owner; a 1Click deposit address paid without its quote, an unsigned, tampered or dry quote, a wrong amount, a refund elsewhere or too much loss → get a fresh live quote, see [sign-intent.md](sign-intent.md)). At `/payout_authorization_id`: no deposit in the payload matches the signed terms (assets, recipient, `amount_in` ceiling, `min_amount_out` floor) → rebuild from a quote inside them, or the owner signs a new authorization |
| `policy_schedule_denied` | `policy` | 403 | outside the owner's `schedule` when it would run (after the timelock); nothing recorded → submit the same request at `meta.available_at`, or owner changes `schedule` |
| `spend_budget_exceeded` | `budget` | 403 | shared USD budget used up. A plain refusal for a request that runs now: no operation, no `FAILED` status, no charge (a timelocked one released over budget ends `FAILED`). Wait for the period to end (`usage.budget.*.resets_at`, or `spend.budget` on a dry run: the whole cap is back then) or owner raises cap, then send the request again |
| `policy_limit_exceeded` | `policy` | 403 | the asset's hourly/daily/monthly limit would be passed (shield counts too). Plain refusal, nothing recorded → wait for the window or owner raises it, then send again |
| `policy_action_limit_exceeded` | `policy` | 403 | `max_actions_per_hour` used up. Plain refusal → wait for the hour or owner raises it, then send again |
| `policy_price_deviation_exceeded` | `policy` | 403 | limit order priced worse than the market by more than `limit_order.max_deviation_bps` (default 100; a sell too far below, a buy too far above), `source.pointer` `/price`; nothing submitted or charged → price closer to the market, or owner changes `limit_order.max_deviation_bps` |
| `market_price_unavailable` | `policy` | 503 | limit order: no fresh USD price for `/base_asset` or `/quote_asset`, so the price cannot be checked; nothing submitted or charged. No `meta.retryable` flag → send again under a new key once `GET /v1/tokens` prices both assets |
| `approval_backlog_full` | `policy` | 409 | `owner_approval` and 100 requests from this agent already wait for the owner's vote; nothing recorded or sent → the owner approves or rejects some with `approval_vote`, then send again. Failed requests take no place |
| `policy_usage_unavailable` | `policy` | 409 | earlier actions have no per-asset count and a limit applies; nothing recorded or sent → clears when they leave the window, or the operator reconciles them |
| `policy_denied` | `policy` | 409 | provider-side policy refused (asset, per-asset limit, hourly rate, …) → owner `policy_update` |
| `wallet_frozen` | `policy` | 409 | owner froze the account → only `agent_unfreeze` resumes. A frozen account whose policy also denies the action answers `policy_action_denied` instead, so never read another code as "not frozen": check `frozen` on `GET /v1/agents/{agent_id}/policy` |
| `policy_not_ready` | `policy` | 409 | latest policy not yet in force → wait for the policy intent to settle |
| `native_method_denied` | `policy` | 403 | the policy's `native` switch for this route is off (incl. `sign_intent`, `sign_in`, `sign_transfer`), or the contract/domain is not listed (incl. a Sign-In-With-Solana domain), or the domain entry's `primary_types` omits the request's `primaryType` → owner `policy_update` |
| `native_contract_forbidden` | `policy` | 403 | native transfer to or call of `intents.near`/`intents.far`; never allowed |
| `signing_policy_denied` | `policy` | 403 | `near/sign-message` recipient not in `native.near.sign_message` |
| `signing_recipient_forbidden` | `policy` | 403 | `intents.near`/`intents.far` are never signing recipients |
| `intents_type_forbidden` | `policy` | 403 | `sign-intent` payload holds an intent other than `transfer`; `source.pointer` names it → remove it |
| `intents_contract_forbidden` | `policy` | 403 | `sign-intent` `verifying_contract` is not `intents.near`/`intents.far`, or a receiver is one of them |
| `intents_signer_mismatch` | `request` | 403 | `sign-intent` `signer_id` is not the signing key's own Intents account (lowercase `0x` address, or hex of the Solana key) |
| `intents_payload_invalid` | `request` | 400 | `sign-intent` `payload` is not the canonical `JSON.stringify` text of a payload, or a field is wrong (`source.pointer`) |
| `intents_deadline_invalid` | `request` | 400 | `sign-intent` `deadline` not RFC 3339 UTC with `Z`, already past, or beyond 300 s (96 h for a payload that pays only 1Click deposits); under a `payout_authorization_id` also later than the authorization's `valid_until` |
| `payout_authorization_invalid` | `request` | 409 | `sign-intent` `payout_authorization_id` (`source.pointer` `/payout_authorization_id`, the reason in `detail`) is unknown or another agent's, not yet signed, already used for another payload or grant, expired, for the other key, or signed by a previous owner; nothing signed → the owner signs a new `payout_authorize`; never retry unchanged |
| `payout_authorization_expired`, `payout_authorization_voided`, `payout_authorization_refused` | — | status `FAILED`, `failure_code` | a `payout_authorize` intent that ended unused: `valid_until` passed; a policy that froze the account or switched the key's `sign_intent` off was applied first (a later unfreeze does not revive it); or the provider refused the payload it was bound to → the owner signs a new one |
| `intents_payload_use_sign_intent` | `policy` | 403 | an Intents payload was sent to `evm/sign-message` or `solana/sign-message`, which always refuse it (no deployment setting allows it) → use `sign-intent` |
| `solana_transaction_forbidden` | `policy` | 403 | `solana/sign-transfer` message is not exactly one allowed SOL/SPL transfer; `detail` says what to change |
| `provider_signature_invalid` | `provider` | 502 | the wallet provider's signature did not verify against the agent's key and was discarded; nothing returned → ask again, report `request_id` if it repeats |
| **Execution / routing** | | | |
| `public_balance_exit_only` | `request` | 400 | `confidential: false` on swap, limit order, transfer or deposit address, or any unshield, live or `dry`; nothing submitted, **never retry**. Omit `confidential` (the confidential balance is the account). Leftover public funds: `shield` them, or `withdraw` with `confidential: false` (the only request that accepts it). A missing or invalid grant is reported first |
| `insufficient_balance` | `balance` | 400/409 | the balance the request spends from (confidential, or the legacy public one for a shield or a `confidential: false` withdrawal) holds less than it spends; nothing submitted or charged. `meta.available_amount` is what it can still spend → fund the account or send at most that. The API's own check is 400 with no history row; a provider refusal is 409 |
| `below_min_amount_out` | `request` | 409 | `min_amount_out` is above the guaranteed output (`quote.min_amount_out`, not the estimate `quote.amount_out`) of a fresh quote for a swap or withdrawal; nothing signed or sent, not retryable → lower the floor to `meta.quoted_min_amount_out` or below (or accept the quote), then a **new** key. Without `min_amount_out` the floor is the fresh quote's own `min_amount_out`. Leave more room for a request a timelock or approval holds: it is quoted when it releases and fails for good on a miss. A dry run whose quote already misses it warns with this code |
| `above_max_amount_in` | `request` | 409 | exact output: `max_amount_in` is below a fresh quote's `amount_in`; nothing signed or sent, not retryable → raise the ceiling to `meta.quoted_amount_in` plus 0.5 to 1%, or ask for less, then a **new** key; leave more room for a request a timelock or approval holds. A dry run whose quote already misses it warns with this code |
| `amount_too_low` | `request` | 400/409 | below the minimum → quote at least `meta.min_amount` (atomic units of the asset sent) when present, else a larger amount. 400: the API's own check (a limit order worth under 0.1 USD, `source.pointer` `/quantity`; a deposit quote); 409: the provider's route minimum |
| `request_no_longer_accepted` | `request` | status `FAILED`, `failure_code` | a timelocked (`QUEUED`) request queued in a shape the API no longer accepts, such as a withdrawal with a `memo`; it never reached the provider and nothing is charged → send it again in the current shape under a **new** key |
| `limit_order_not_found` | `request` | 404 | `GET`/cancel of an order id that is not this agent's → read `GET …/limit-orders` for the ids |
| `limit_orders_open` | `api` | 409 | `agent_delete`: an order is not payout-final yet; checked before `deletion_assets_remaining`, and a fill or refund would land in a deleted account → cancel the orders (or freeze, which cancels them), wait until each `is_payout_status_final`, then delete (see [limit-orders.md](limit-orders.md)) |
| `custody_native_balance_required` | `balance` | 409 | the agent's own NEAR account holds less NEAR than the call costs; nothing sent. `meta.available_amount` (held) and `meta.min_amount` (cost) are in yoctoNEAR → fund that account, then a **new** key |
| `route_unavailable` | `provider` | 409 (400 on deposit) | no route or liquidity for this pair or amount (an Ondo or Earn token has a minimum swap size set by its liquidity: try more); nothing submitted. Repeating the request won't help → try a different amount or pair under a new key |
| `unsupported_chain`, `unsupported_token`, `invalid_address` | `request` | 400/409 | change chain/asset/address. `invalid_address`: the recipient is not a valid address for the chain (refused before the policy is read) or the account does not exist (a named NEAR recipient the API checks answers 400; a provider refusal answers 409). Nothing was sent |
| `recipient_storage_unregistered` | `request` | 409 | a withdrawal (or its preview) of a token to a NEAR account with no storage registered on that token's contract (NEP-141 `storage_deposit`); the transfer cannot land. Not retryable; nothing sent → register the recipient's storage on that token contract, then send again under a **new** key (or move the funds inside NEAR Intents). Not `invalid_address`, which now means only an invalid address or a missing account |
| `near_rpc_unavailable` | `api` | 503 | NEAR RPC did not answer. On a `transfer`, a named recipient could not be checked; on `agent_delete`, the RPC operators did not answer or did not agree on the account. Retryable, nothing sent → retry the same request (same key) shortly |
| `owner_verification_unavailable` | `api` | 502 | the NEAR owner's key could not be checked: the RPC operators did not answer or did not agree (an owner proof, or the FullAccess check); never an invalid signature. Retryable, nothing sent → retry the same request (same key) shortly |
| `wallet_busy` | `provider` | 409 | another money op on this wallet is running; nothing sent, refusal recorded (not retryable) → after it finishes, a **new** key |
| `spend_price_unavailable` | `budget` | 503 | no fresh USD price for budget accounting. Plain refusal, nothing recorded → send again once `GET /v1/tokens` shows a price |
| `authorization_stale` | `auth` | 409 | grant/key revoked or policy/owner changed between admission and dispatch → re-evaluate. A request held for owner approval whose authority lapsed settles `FAILED` with it (`details.never_executed`, charge released); a later approve vote is refused with it |
| `deposit_quota_exceeded` | `api` | 429 | 100 deposit addresses / 24 h for this agent → wait `available_at` |
| **Provider (wallet service/1Click) state** | | | |
| `provider_unavailable` | `provider` | 503 | the provider or the quote service behind it did not answer → read `/v1/network` (`one_click`). With `meta.retryable`: same request, same key, after `Retry-After`. Without it the refusal is recorded (nothing submitted): new key once the provider is ok. Generating an on-chain policy change returns it (retryable) when the chain cannot be reached to read the wallet's freeze state. `agent_delete` returns it when the balances cannot be read |
| `provider_limit_reached` | `provider` | 429 | custody provider's daily quota for this wallet: 1,000 operations / rolling 24 h, `dry` previews included, quotes not; nothing sent → new work at `available_at` (don't burn the quota on repeated previews) |
| `provider_rate_limited` | `provider` | 429 | a provider's rate limiter refused before running; nothing sent; always `Retry-After: 10`. With `meta.retryable` (reads, and calls that took a key): same request, same key, after it. Without it the refusal is recorded → new key after the wait |
| `provider_refused` | `provider` | 409 (400 on a deposit quote) | the provider refused these terms; on a quote `detail` quotes 1Click's reason. Nothing sent or charged, repeating won't help → change the request, new key |
| `provider_spend_record_invalid` | `provider` | 502 | the provider cannot read the spend it stored for this account on one token and window, so it cannot apply that limit. Nothing signed or charged, recorded; repeating won't help until the provider repairs it → report the request id |
| `provider_response_invalid`, `provider_request_mismatch` | `provider` | 502 | treat outcome as unknown → poll status of the same id |
| **Owner intents** | | | |
| `intent_expired` | `auth` | 409 | generate a new intent |
| `intent_payload_mismatch`, `intent_standard_mismatch`, `intent_type_mismatch` | `auth`/`request` | 409 | submit exactly what was generated, with the right standard/type |
| `signature_invalid` | `auth` | 400 | malformed wallet output → submit exactly what the wallet returned |
| `signer_mismatch`, `owner_proof_invalid`, `policy_delegate_signature_invalid` | `auth` | 401/409 | wrong account, a NEP-413 key the owner account does not hold, or altered bytes (see [signing.md](signing.md)) |
| `owner_key_not_full_access` | `auth` | 403 | the NEAR key that signed is a function-call key, or (on a `nep366` delegate) not a key of the owner account. Any live FullAccess key of the owner account signs; a function-call key never does → sign with a FullAccess key |
| `owner_nonce_invalid` | `auth` | 409 | intent used/expired → regenerate |
| `owner_command_stale` | `auth` | 409 | signed for an earlier owner state, or the signature of a deletion that was later restored → generate a new intent and sign again |
| `deletion_assets_remaining` | `balance` | 409 | `agent_delete`: the wallet holds a public or confidential balance, including funds that arrived since the owner signed (the API reads the balances again right before committing; an unreadable balance there is `provider_unavailable`). Nothing was retired; a failure at that final read is recorded `failed` and the agent stays archived and restorable → withdraw the funds, then delete again |
| `intent_generation_recovery_required` | `api` | 409 | retry `generate-intent` with the same idempotency key |
| `policy_revision_conflict` | `policy` | 409 | re-read policy, regenerate with new `expected_revision`, re-sign |
| `policy_too_large` | `policy` | 400 | the policy's encrypted form is over 15,360 bytes, more than the custody contract can log in one write. Refused at generate-intent, before the owner signs, and also by submit-intent; nothing sent → allow fewer assets, per-asset limits or contracts, generate again. Repeating it unchanged won't help |
| `provider_policy_unavailable` | `provider` | 503 | an on-chain policy change could not read the wallet's policy record from the chain, or the chain holds none; nothing sent → try again later (see `provider_unavailable` for an unreachable chain) |
| `policy_reconciliation_required` | `policy` | 409 | another policy intent still open → wait |
| `policy_change_throttled`, `agent_unfreeze_throttled` | `policy` | 429 | cooldown → wait `available_at` |
| `wallet_already_frozen`, `wallet_already_unfrozen` | `request` | 409 | no-op; state already as requested |
| `owner_type_unsupported` | `auth` | 400 | this deployment does not accept that owner type for new agents (check `supported_owner_types` on `GET /v1/network`; EVM is off by default until the final EVM wallet build) |
| `agent_creation_quota_exceeded` | `api` | 429 | 100 agents/24 h → wait or request quota |
| `agent_not_bound` | `request` | 409 | onboarding not finished → wait for `agent_create` SUCCESS |
| `agent_archived`, `agent_deleted`, `agent_deletion_pending` | `policy` | 409 | lifecycle state forbids it; restore or stop |
| `pause_before_archive`, `unpause_before_restore` | `request` | 409 | `agent_freeze` before `agent_archive`; `agent_unfreeze` before `agent_restore` |
| `sponsor_busy` | `api` | 503 | `generate-intent` or `submit-intent`: the sponsor's keys are busy, or an earlier write of the same owner key is still in flight; nothing was sent. With `meta.retryable` → send the same request (same key) after `Retry-After` |
| `sponsor_balance_insufficient` | `api` | 503 | retry the same submit later |
| `transaction_unconfirmed` | `api` | 503 | retryable; broadcast but unconfirmed → poll status, or repeat with the **same** key (never sends twice); never as new work |
| `execution_not_cancellable` | `request` | 409 | op already left `QUEUED` |
| `approval_closed`, `approval_already_voted`, `approval_not_allowed` | `request`/`auth` | 409 | read the approval's current state. A held approval that lapsed settles `FAILED` with `authorization_stale` or `expired` (`details.never_executed`, charge released); voting on it is `approval_closed` |
| `approval_not_recorded` | `request` | 409 | an approve vote for a request the API has no record of yet (settlement has not observed it); consumes nothing → send the same signed vote again in a few minutes. A reject needs no record (a reject whose vote status has `details.repeat_required: true` is still pending: sign another) |
| `approval_signature_invalid` | `auth` | 401 | the vote was not signed by the owner's key or wallet → regenerate and sign again |
| `approval_vote_unsupported` | `provider` | 409 | the provider lists no such owner wallet build on this network → ask the operator; nothing was stored |
| **Grants** | | | |
| `grant_limit_reached` | `grant` | 409 | 50 live grants → revoke unused |
| `grant_credential_reused` | `grant` | 409 | new token per grant. `generate-intent` for `grant_issue`, or for `agent_create` with `grant` (no agent is created). Not an error once the agent exists: a token another onboarding bound first leaves the agent created without the grant, as the status `details.grant_install: "refused:grant_credential_reused"` |
| `grant_expiry_invalid` | `grant` | 409 (400 for `agent_create` with `grant`) | `expires_at` must be future and ≤365 days; for `agent_create` with `grant` also later than the 10-minute signing window (400, `source.pointer` `/grant/expires_at`). A grant that expired before the confirmation arrived is not an error: the agent is created and `details.grant_install` is `"refused:grant_expired"` |
| `grant_credential_invalid` | `request` | 400 | `generate-intent` for a federated `grant_issue` (also `submit-intent` if the issuer registry or the API's URL changed since): untrusted issuer without `jwks`, `jwks` for a trusted or vendor-domain issuer, missing required claims, an `audience` for an issuer other than Entra ID (leave it out) or none for Entra, or a weak key. Nothing was signed; read `detail` and `source.pointer`, fix the credential, generate again. Never retry unchanged |
| `subject_token_invalid` | `auth` | 401 | `POST …/grants/token`: the subject token was refused (signature, issuer, audience, lifetime, format, a claim that no grant pins, or a key assertion already exchanged). The cause is not disclosed. Get a **fresh** identity token for exactly `oidcGrantAudience(baseUrl, agentId)` (the audience the grant names for Entra), or sign a **new** assertion with a new `jti`; never resend the same one. Still refused: the grant's issuer, audience or claims do not match this workload, or the grant is revoked or expired → ask the owner |
| `grant_proof_invalid` | `auth` | 401 | an `X-Grant-Proof` was refused (grant id, signing key, `aud`, `htm`, `body_sha256`, `idempotency_key`, lifetime, format, or a spent `jti`). Nothing ran. Sign a **new** proof (new `jti`) for the live `public_key` grant and the exact request, keeping the original `grant_id`, `Idempotency-Key` and body bytes. Still refused with every claim right: the grant was revoked or expired (read `GET …/grants`) → ask the owner |
| `grant_ambiguous` | `grant` | 409 | several live grants with different credentials accept this token → send `grant_id` (SDK `grantId`) from `GET …/grants`; for a renewed credential the longest-lived grant is used |
| `grant_session_limit_reached` | `grant` | 429 | the grant holds 100 live sessions; nothing opened → exchange again at `meta.available_at` / `Retry-After`, and reuse a session until it nears expiry instead of exchanging per request (one `forGrantSession` client per grant) |
| `issuer_unavailable` | `api` | 503 | the identity provider's signing keys could not be read, so the token could not be checked; `meta.retryable` → repeat the exchange after `Retry-After` (a token signed by a key just rotated reads this too). Cached keys keep verifying for up to an hour. If it persists, the issuer URL or host is wrong or down: check the grant's `issuer`, report `request_id` |
| **Recovery** | | | |
| `operation_not_recoverable` | `api` | 409 | not UNCERTAIN, already dispatched, non-recoverable kind, or other API key → keep polling |
| `operation_recovery_unavailable` | `api` | 409 | another recovery running → poll |
| `agent_not_found`, `grant_not_found`, `intent_not_found`, `operation_not_found`, `approval_not_found` | `request` | 404 | wrong id or another account's; pass `correlation_id` exactly as returned |
| `transparency_checkpoint_behind` | `api` | 409 | the server's published log is older than the checkpoint you sent as `from_size`; keep your trusted checkpoint, never reset it, and retry after the server recovers |
| `receipt_not_available` | `request` | 409 | the operation has not completed, failed, or is not a transfer, withdrawal, swap, limit order or deposit (shield, unshield, native signing) → read it with `GET /v1/status`; prove it with the operation proof |
| **Disabled** | | | |
| `transparency_log_disabled` | `api` | 501 | this deployment keeps no transparency log; operation proofs and receipts are unavailable |

**Native NEAR outcomes are statuses, not HTTP errors.** A `native/near/transfer` or `native/near/call` reads
`SUCCESS` only once two RPC operators agree NEAR finalized a transaction that is exactly the request;
until then `PROCESSING`. A finalized failure is `FAILED` with `native_transaction_failed` and the chain's reason (never resent). A transaction that is not the request is `NEEDS_REVIEW` with
`native_transaction_mismatch`; one NEAR still does not know 30 minutes after dispatch is `NEEDS_REVIEW` with
`native_transaction_unconfirmed`. Stop and review those; see [status-and-recovery.md](status-and-recovery.md).

**A first grant that was not installed is a status too.** An `agent_create` signed with a `grant`
settles `SUCCESS` when the agent exists, whatever happened to the grant. Read `details.grant_install`:
`"installed"`, `"refused:grant_credential_reused"` (another onboarding bound the token first),
`"refused:grant_expired"` (confirmation arrived after `expires_at`), or `null` (no grant, or not
activated yet). On a refusal the token cannot act: the agent has no grant, so have the owner sign a
`grant_issue` with a new token. Do not retry the `agent_create`.

**Failed policy writes are statuses too.** A `policy_update` (or `agent_create`) whose transaction was relayed but
whose inner receipt failed settles `FAILED` with `failure_code: "policy_transaction_failed"`: the revision was not
applied. Read `GET …/policy`, fix the cause, then generate and sign a new intent.

**Dry runs warn with the live codes.** The account's rules do not refuse a swap quote, limit-order preview or withdrawal
preview (`dry: true`): it returns `200`. Each one the live request would fail is a `warnings[]` entry
whose `code` is the live code: `policy_action_denied`, `policy_destination_denied`,
`policy_asset_denied`, `policy_transaction_limit_exceeded`, `policy_schedule_denied` (with `available_at`), `spend_price_unavailable`,
`spend_budget_exceeded`, `policy_limit_exceeded`, `policy_action_limit_exceeded`,
`policy_usage_unavailable`, `approval_backlog_full` or `insufficient_balance` (with `available_amount`), and for a limit order
`amount_too_low`, `policy_price_deviation_exceeded` or `market_price_unavailable`, with the same meaning
and the same layer to change. Such a code in `warnings` means the live request will be refused with
it: tell the user, reduce the amount, wait, or ask the owner to change the policy. A withdrawal
preview can also warn `provider_would_refuse`: the wallet provider's own dry run would refuse the
withdrawal, and `detail` holds its reason; change the request rather than sending it. An asset
`GET /v1/tokens` does not list (`unsupported_token`) or an invalid recipient (`invalid_address`)
refuses the quote itself with 400, before any provider call; a recipient with no storage on the
token's contract is refused `recipient_storage_unregistered` (409). A
withdrawal preview that reaches the provider counts toward the wallet's 1,000 custody
operations per rolling 24 h, rule warning or not. An archived, deleted or frozen
account gets no quote: a swap quote and a withdrawal preview are both refused with 409
`agent_archived`, `agent_deleted` or `wallet_frozen`, reach no provider.

## Retry rules

1. **Client timeout or network error on a write**: you don't know if it landed. Retry with the
   **same** `Idempotency-Key` and identical body (safe), or read status if you got a
   `correlation_id`. Never invent a new key for the same intent to "unstick" it.
2. **Refusal codes (403, most 409)**: the request is wrong for the current state. Retrying the
   same thing won't help; change state (policy, grant, balance) or the request. Let `layer` pick
   the move: `policy`/`budget` → ask the owner; `balance` → fund or send less; `request` → fix it;
   `provider` + `meta.retryable` → same key, later.
3. **Server failures** (`internal_error` 500, `database_busy` 503, `transaction_unconfirmed` 503,
   all with `meta.retryable`): the request may have taken effect. Repeat it with the **same** key,
   which replays or reconciles it, or read status. If you lost the response before storing the
   `correlation_id`, [look the key up](status-and-recovery.md#lost-the-response-look-the-key-up).
   Never a new key: that can spend twice.
4. **Proven refusals** (`public_balance_exit_only`, `route_unavailable`, `below_min_amount_out`, `above_max_amount_in`, `wallet_busy`, a recorded `provider_unavailable`, and
   the policy/grant/validation refusals in the decision table): nothing was sent. A refusal
   recorded as an operation's outcome replays under its key, so a later attempt is a new request →
   **new** idempotency key. Budget and limit refusals of a new execution
   (`spend_budget_exceeded`, `spend_price_unavailable`, `policy_limit_exceeded`,
   `policy_action_limit_exceeded`, `policy_usage_unavailable`) and the API's own `insufficient_balance` (400) are
   plain refusals: no operation, no `FAILED` status, no charge; the same key is judged again and refuses
   again while the cause lasts. `FAILED` is recorded only for a request that loses a concurrent race, or a timelocked one released over budget or a limit (its key then replays that outcome). Only proven
   refusals permit a new key. A `FAILED` or `REFUNDED`
   status is **not** such proof: a partial failure is `FAILED`. Read its `details` and the
   balances, and send new work only as an explicit decision, never as an automatic retry.
5. **Earlier work under the key** (`intent_generation_recovery_required`,
   `operation_not_recoverable`, `operation_not_pending`, any error from `/recover`, and any error
   after a server failure or lost response): the original outcome may still be unknown. Keep the original key and
   `correlation_id`, read status, and never start the same work under a new key.
6. **Throttles** (429): wait until `available_at` / `Retry-After`.
7. **Status-level outcomes** (`FAILED`, `REFUNDED`, `UNCERTAIN`, `NEEDS_REVIEW`) are not HTTP
   errors; see [status-and-recovery.md](status-and-recovery.md).
8. **Grant credentials** (`subject_token_invalid`, `grant_proof_invalid`, `grant_ambiguous`,
   `grant_session_limit_reached`, `issuer_unavailable`, `grant_credential_invalid`): the exchange
   takes no `Idempotency-Key` and moves no money, so these are safe to repeat once fixed. Repeat a
   **proof** call with a new proof but the same `Idempotency-Key`, body and `grant_id` (the original
   attempt may have been admitted: that key finds it). Never reuse a spent assertion or proof, and
   never fall back to sending both grant headers (`validation_failed`).

## Workload identity

What an agent does for the federated-grant codes, at a glance:

| Code | Retry? | Do |
|---|---|---|
| `subject_token_invalid` | not as is | re-read the platform token (or sign a new assertion), check the audience, then ask the owner if it persists |
| `grant_proof_invalid` | with a new proof | same key, body and `grant_id`, new `jti`; ask the owner if the grant is gone |
| `grant_ambiguous` | with `grant_id` | pick it from `GET …/grants` |
| `grant_session_limit_reached` | at `available_at` | reuse sessions |
| `issuer_unavailable` | yes, `Retry-After` | repeat the exchange |
| `grant_credential_invalid` | no | fix the credential, generate again |

Never put identity tokens, `ngs_`/`ngt_` tokens or proofs in an error message, log or model context.

## Wrapping errors in your code

TypeScript SDK: `AgentApiError { status, code, title, detail, retryable, availableAt, retryAfterSeconds,
minAmount, requestId, errors, idempotencyKey, layer, availableAmount }` (raw HTTP: `errors[0].layer`, `errors[0].meta.available_amount`,
the `Retry-After` header; `retryAfterSeconds` from SDK 0.7.2 is that header in whole seconds, set when the response sent one; `minAmount` from SDK 0.7; earlier versions read
`errors[0].meta.min_amount`); transport failures throw `AgentApiRequestError { idempotencyKey }`.
The Python/Rust assets mirror this (`AgentApiError.code`, `.available_at`, …; Rust
`Error::Api { … }` with `error.code()`).

For AI agents, convert errors into short tool results that name the layer and the fix, e.g.
`"refused by account policy: withdraw is not enabled. Ask the owner to allow withdrawals."` —
never echo API keys, grant tokens, or full request headers into model context.
