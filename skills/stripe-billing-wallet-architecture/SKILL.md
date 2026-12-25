---
name: "stripe-billing-wallet-architecture"
description: "Design, build or review subscription billing with Stripe and a credit wallet: checkout and customer portal, signed and deduplicated webhooks, a versioned plan and price catalog, paid-invoice credit grants, hold/settle/release of credits per AI run, an append-only ledger, reconciliation jobs, and test/live separation. Use when adding payments, credits or usage billing, or debugging double charges, missing credits or webhook problems."
---
# Stripe billing and credit wallet architecture

## Principles
- The payment provider owns money and subscription state. Your database owns credits and access.
- Credits are granted only from a verified, deduplicated paid-invoice event, inside one database transaction.
- Never trust a browser redirect, a success URL, client fields or provider metadata to grant anything. The success page only waits and reads the backend.
- Self-serve routes (checkout, plan change, cancel, portal) only ask the provider. They do not write local billing state. The webhook writes it, and clients wait for an update event.
- The ledger is append-only. Fixes are new rows, never edits.

## Data model
- **Plan**: key, rank (for upgrade vs downgrade), fixed monthly credits, limits.
- **PlanPrice**: one row per plan and billing interval, with amount, provider price id and an "available" flag. Append-only: changing a price closes the old row and opens a new one, so old invoices still resolve. A provider price id is never reused.
- **Profile**: linked provider customer id, plus a pointer to the open checkout session.
- **Subscription**: one per user, with provider subscription id, status, interval, pending plan/interval, cancel-at-period-end, and freeze time and reason.
- **SubscriptionPeriod**: one paid cycle, unique on the provider invoice id.
- **Credit batch**: an amount with an expiry, tied to a period and month index. Unique per period and month.
- **CreditLedger**: signed rows of type issue, usage, expiry, adjustment or admin, each with a unique idempotency key.
- **CreditReservation**: a hold per run (unique per run) with status held, settled, released or expired.
- **ProviderEvent**: unique provider event id, processedAt (set only after commit), attempts, lastError, short summary.
- **IdempotencyKey**: per user, key, method and path, with a request hash and the stored response.

## Checkout and subscription lifecycle
1. Checkout takes {plan, interval}. Refuse an unknown plan, or an interval that is not on sale.
2. Refuse checkout if the user already has a subscription that has not ended, or one that is frozen. A second subscription means a second charge.
3. Create the provider customer once, with an idempotency key derived from the user id. Save it only if still empty.
4. Reuse an open checkout session for the same price. If the user picked another plan, expire the old session so both cannot be paid.
5. Create the session with an idempotency key, success and cancel URLs on your own site, and a stored expiry. Return its URL.
6. The portal session is created for the linked customer with a fixed portal configuration.
7. Plan change by rank: a higher plan starts now at full price with no proration. A lower plan, or the same plan on another interval, is scheduled for the end of the paid period. The same plan and interval renews early. Refuse changes while a cancel is pending. A scheduled change can be taken back before the period ends.
8. Cancel always takes effect at the end of the paid cycle. Resume undoes it.

## Webhook ingestion
1. Read the raw body (size limit about 1 MiB). Do not parse JSON first.
2. Verify the signature over the exact bytes, with a timestamp tolerance (about 5 minutes). Accept any of several configured secrets so secrets can rotate. A bad signature gets 400 with no reason given. No secret configured gets 503.
3. Insert the event row first, outside the transaction, ignoring duplicates. If processedAt is already set, answer 200 and stop. A row without processedAt is a failed or running attempt, so try it again.
4. Prepare outside the transaction: any provider calls, such as fetching the invoice or re-reading the subscription.
5. Apply in one transaction: lock the event row and re-check processedAt, take a per-customer advisory lock so one customer's events run one at a time, run the handler, then set processedAt.
6. After commit: alerts and a "billing updated" push to the user's apps. A failure here is logged and does not undo the event.
7. On failure: increase attempts, store a sanitised error, answer 500 so the provider retries.
8. Exempt the webhook from per-IP rate limits. A 429 only causes retries.

### Event effects
- **invoice.paid**: the only event that opens a period and issues credits.
- **checkout.session.completed**: links the customer to the user. Grants nothing. A customer already linked is never replaced; a mismatch raises an alert.
- **subscription created/updated/deleted**: re-read the subscription from the provider (a fresh read beats a late or out-of-order event) and mirror status, pending cancel and schedule. Never creates credits.
- **payment_failed / action_required / finalization_failed**: alert and tell the user. The status turns past_due through the subscription event.
- **Full refund**: freeze, end the period as refunded, expire its unspent credits, cancel at the provider, alert. A partial refund only alerts.
- **Dispute opened**: freeze, cancel at the provider, alert. An inquiry only alerts. **Dispute closed**: lost revokes credits; won lifts a dispute freeze.
- **Fraud warning**: freeze and alert.

## Paid invoice to credits (one transaction)
1. Refuse a non-USD currency, an unknown customer, an unknown price, or an amount below the plan price.
2. Skip a duplicate (the invoice already has a period), a stale invoice (period over, or not newer than the current one), or a frozen subscription.
3. A second live subscription for a user who already has one: open nothing. Write a durable cleanup row in the same transaction, then cancel and refund at the provider after commit. Mark each step done, and retry only what is left, so a refund is never asked twice. Alert after repeated failures.
4. Lock the user row. Close the old active period with a reason. Open the new period, unique on invoice id.
5. Issue the first month's batch (the plan's fixed monthly credits) with a ledger "issue" row keyed by invoice id. For multi-month intervals, a monthly grant job issues later months once each (unique per period and month, row lock).
6. Upgrade or early renewal: the old batch keeps its own expiry. No rollover.

## Wallet: hold, settle, release
- **Balance** = sum of ledger rows on active, unexpired batches. **Available** = balance minus held reservations.
- **Reserve** at run start, in the same transaction that creates the run, and only if the user has paid access. A database trigger locks the user row and rejects a hold larger than available, so concurrent runs cannot overspend. The hold has a TTL.
- **Grow** a running hold toward a target (not by adding), only by the leg that owns the run, never past available.
- **Settle** at run end, idempotently: lock the reservation; if already settled, return the first result. Charge the real usage from saved messages, each paid by the batches valid when that message was saved, earliest expiry first. Write "usage" rows keyed by run and batch. Mark the reservation settled, which frees the unused part. Cap the charge at the balance and record any shortfall.
- **Release** a hold that was never used. It does nothing if already settled or released.
- **Late usage changes** (for engines that report usage later): book the difference as an "adjustment" row, once per run.
- **Crash mid-run**: the sweep finds holds past their TTL, interrupts the run, charges what its messages cost, and frees the hold if nothing was billed. Abandoning a run is never free.
- **Expiry**: the sweep writes an "expiry" row for each batch past its expiry and marks it expired. It keeps a batch while a hold placed before its expiry is still open. It is idempotent.
- **Database guards**: the ledger cannot be updated or deleted; a batch balance cannot go below zero; a ledger row's user must own the batch; row types must match the sign of the amount.

## Access rule
Paid access = an active period that has started and not ended, on a subscription that is active or past_due and not frozen. past_due keeps access only while the already-paid period lasts. A failed renewal grants no new period. Starting a run refuses without access.

## Upkeep and reconciliation jobs
- **sweep**: expire batches and stale holds.
- **grant-months**: issue monthly batches for multi-month periods.
- **retry-events**: re-fetch unprocessed events from the provider and process them again. Alert after repeated failures, or when the provider no longer has the event.
- **retry-duplicates**: finish cancelling and refunding second subscriptions.
- **reconcile**: compare local subscriptions with the provider and repair status drift. If the provider shows paid but no local period exists, alert and never create credits.
- Alerts carry ids only, never amounts or names, and are stored for an admin list.

## Admin changes
Admin credit changes lock the user and batch, write one "admin" ledger row and an audit row with the reason, and require an Idempotency-Key. The same key and body returns the first answer. The same key with a different body is a conflict. A removal that would go below zero, or take held credits, is refused. Ending a subscription the provider no longer has is allowed only after the provider confirms it does not exist.

## Test vs live separation
- In production, refuse test-mode keys. Outside production, refuse live keys.
- Catalog sync commands accept only test-mode keys unless a separate, owner-approved live step exists.
- Dev grant commands refuse unless the environment is development or test and the database is local or a dev project.
- Pin the provider API version in one client factory, and check that the webhook endpoint uses the same version.
- A live-only receiver can also reject events whose livemode flag does not match.

## Keeping clients in sync
After a committed billing change, push a "billing updated" event on the user's stream. Desktop and web then re-read the subscription and balance from the backend. The backend decides access; clients only display it.

## Tests to have
- Signature: bad, stale, rotated secret, oversized body.
- Duplicate and replayed events, out-of-order subscription events, crash between insert and commit.
- Duplicate subscription, underpaid invoice, unknown price, frozen user.
- Concurrent reservations cannot overspend. Settling twice charges once.
- Conservation: random sequences of payments, replays, upgrades, spending, refunds, disputes and sweeps keep every invariant.
- Access matrix over status, period, time and freeze.

## Smells
- Granting credits on the success redirect or from client input.
- Parsing the webhook body before verifying it.
- Treating "event row exists" as "event processed".
- Editing ledger rows or balances in place.
- Calling the provider while holding database locks.
- Retrying a refund without recording which steps already finished.
