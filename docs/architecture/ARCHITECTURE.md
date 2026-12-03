# Architecture — SubscriptionBox

Status: proposed minimal design for the ₹29,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules.** Modules: operator/subscriber identity → service area/plans → prepaid/manual payment/receipt → subscription/paid period/credits → cutoff-based skip/pause/schedule → locality-grouped delivery export → audit. Every mutation passes server-side validation and service/subscriber scope authorization. No payment gateway, auto-debit, route optimizer, driver app or multi-city module exists.

Data flow: plan/payment → active subscription/paid period → versioned schedule/cutoff evaluation → skip/pause/credit events → daily scheduled deliveries → locality-grouped export. Schedule and export are synchronous/idempotent at this scope. No external provider call occurs.

## Conceptual data model and access

- `ServiceArea(id,businessId,name,localities,status)` — Operator read/write; Subscriber read approved; Worker read.
- `Plan(id,businessId,serviceAreaId,name,frequency,priceMinor,currency,deliveryDays,status,version)` — Operator read/write; Subscriber read active; Worker read.
- `Subscriber(id,businessId,name,contactRef,locality,address,status)` — Operator read/write; Subscriber read/update own permitted fields; Worker read.
- `Subscription(id,subscriberId,planId,status,paidThrough,credits,version)` — Operator read/write; Subscriber read own; Worker read/compute.
- `Receipt(id,businessId,subscriptionId,amountMinor,currency,paymentReference,receivedAt,status,createdBy)` — Operator read/write; Subscriber read own; Worker read. Unique business + payment reference.
- `Delivery(id,subscriptionId,serviceDate,locality,status,scheduleVersion)` — Operator read/write/mark delivered; Subscriber read own; Worker create/update. Unique subscription + service date.
- `SkipPauseEvent(id,subscriptionId,action,dateRange,reason,actor,cutoffVersion,createdAt)` — Operator read/override; Subscriber read/create own; Worker read.
- `CreditLedger(id,subscriptionId,sourceType,sourceId,amount,ruleVersion,createdAt)` — Operator read; Subscriber read own; Worker create. Append-only.
- `ExportBatch(id,businessId,serviceDate,exportNumber,status,fileKey,createdBy,createdAt)` — Operator read/create; Worker render. Unique export ID/number.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact subscriber/payment/address fields.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with currency. Schedules/credits/exports are versioned and idempotent. Exact constraints/retention are implemented after SB-01 to SB-06 close.

## State flow and invariants

Subscription: `active → paused → resumed_or_expired`; delivery: `scheduled → skipped_or_delivered`

- Valid prepaid/manual payment activates/extends `active` under SB-01/SB-05; expiry moves to `resumed_or_expired` with `expired` when no paid period remains.
- Subscriber pause before cutoff: `active → paused`; resume: `paused → resumed_or_expired` with `resumed` and schedule regeneration under SB-03.
- Delivery scheduling creates `scheduled`; skip before cutoff: `scheduled → skipped_or_delivered` with `skipped` and credit effect under SB-02. Delivered is marked by the operator under SB-04.
- Pause/skip after cutoff is rejected unless an operator override with reason is approved; overrides are audited.
- Daily export includes only `scheduled` deliveries for the date/service area, grouped by locality. Skipped/paused/expired records are excluded and counted in the export summary if approved.
- Re-running schedule/export for the same subscription/date/version is idempotent and does not duplicate deliveries or export batches.

Reject invalid transitions and stale versions. A failed payment/schedule/export leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-service scope. Every plan, subscriber, subscription, payment, delivery and export query checks service and subscriber ownership; anonymous access is limited to explicitly published plan fields.
- Use one maintained auth mechanism with secure sessions. Operators manage; subscribers read own and request own skip/pause; worker cannot approve payments, change plans or override cutoff.
- Validate plans/prices, payment references, cutoff/time zone, skip/pause dates and export fields; parameterize database access. Escape spreadsheet formulas.
- Record audit for plans, payments, subscriptions, skip/pause/credits, deliveries, exports and denied attempts. Keep addresses/payment references out of logs/public pages.
- Use synthetic subscribers until production approval. Agree retention/backup and offboarding before live subscriber/address data.

## Product-specific safety / design decisions

- One service area and approved localities; no multi-city or route-optimization claim.
- Payments are prepaid/manual records with unique references; no auto-debit or payment verification.
- Cutoff, pause and credit effects are versioned and auditable; operator overrides require reason.
- Daily exports include only active scheduled deliveries, grouped by locality; skipped/paused/expired are excluded.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
