# Pilot specification — SubscriptionBox

Status: **Proposed for client confirmation**. Price: **₹29,500**. Buyer: local tiffin/daily-subscription service. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Local subscription services manage daily plans, skips and delivery lists in notebooks and chat. The buyer is one service operator; the buyer pays the studio **₹29,500** and pays hosting directly. Today the operator records prepaid/manual payments, takes skip/pause requests before a cutoff and groups deliveries by locality in a spreadsheet. The job is to manage one service area's daily plans, record prepaid/manual payments, allow cutoff-based skip/pause and export a locality-grouped delivery list. The buyer can show tomorrow's delivery list and a clear subscription/credit trail without auto-debit or route optimization. Success means F1–F4 pass, cutoffs/credits are deterministic, paused/skipped deliveries are excluded correctly and exports match the approved service area.

Current cost baseline to confirm before M1: subscribers/deliveries per day, list-preparation minutes, skipped-delivery errors and current notebook/software spend. No numeric route, retention or time-saving claim is made.

### Constraints and assumptions

One service area, one operator, approved plan frequencies/prices, one cutoff/time zone, one delivery-export template and one production environment. No automated route optimization, driver app, production auto-debit or multiple cities. The client supplies plan frequency/pricing, cutoff/credit rules, pause/resume/expiry, export fields, receipt handling and locality/service-area limits.

## 2. FRD-level behavior

### Roles and permissions

- **Service operator:** manages plans/service area, subscribers, prepaid/manual payments, skip/pause rules, delivery schedule and exports.
- **Subscriber:** views own plan/subscription/credits, requests skip/pause before cutoff and views own delivery status; cannot edit plans/payments or other subscribers.
- **Worker/service:** computes schedules, cutoff eligibility, credits and delivery projections; cannot approve payments, change plans or override cutoff without an operator action.
- **Anonymous/public:** no access to plans beyond explicitly published marketing fields, subscribers, payments, schedules or exports.

### F1 — Manage one service area's daily plans

- **Actor:** Service operator.
- **Input:** plan name, frequency, price/currency, service localities, delivery days and active status.
- **Output:** `Plan` and `ServiceArea` with approved localities and schedule rules.
- **Validation:** required fields, positive price, valid frequency/days, bounded localities and one service area; no multiple cities.
- **Empty state:** no plans shows an empty catalog and a create-plan action.
- **Error state:** invalid price/frequency/locality leaves the prior plan unchanged and shows field errors.
- **Permission failure:** subscriber/worker/anonymous cannot create/edit plans or read another operator's configuration.

### F2 — Record prepaid/manual subscription payments

- **Actor:** Operator records; subscriber views own.
- **Input:** subscriber, plan, amount, prepaid period/credits, manual/UPI reference, received date and receipt note.
- **Output:** `Subscription` and `Receipt` with paid period/credits and status.
- **Validation:** positive amount/currency, unique operator + payment reference under SB-05, valid plan/subscriber and approved receipt handling; no auto-debit/payment verification.
- **Empty state:** no payments shows a true empty receipt list and a record action.
- **Error state:** duplicate reference, invalid amount/period or stale subscription leaves the prior ledger unchanged and shows a retryable error.
- **Permission failure:** subscriber/worker/anonymous cannot record/alter payments or read other subscribers; cross-service access is denied.

### F3 — Allow skip/pause before configurable cutoff

- **Actor:** Subscriber requests; operator may override under SB-02; worker computes.
- **Input:** subscription, delivery date/date range, skip or pause/resume action, current time/time zone and cutoff rule.
- **Output:** `Delivery` in `scheduled`, `skipped_or_delivered` or subscription in `active`, `paused`, `resumed_or_expired`, with credit effect.
- **Validation:** active subscription/service date, request before cutoff and valid pause/resume/expiry; overrides require operator reason.
- **Empty state:** no scheduled deliveries shows a true empty calendar and no skip action.
- **Error state:** after-cutoff, expired subscription or stale version leaves the prior schedule unchanged and shows a clear message.
- **Permission failure:** subscriber cannot skip another subscriber or override cutoff; worker cannot change plans/payments; anonymous access is denied.

### F4 — Export daily delivery list grouped by locality

- **Actor:** Operator.
- **Input:** delivery date, service area/localities, approved export fields and export action.
- **Output:** `ExportBatch` CSV/approved format grouped by locality with subscriber/address/plan/delivery status fields.
- **Validation:** only active scheduled deliveries for the date/service area, approved fields/order, formula escaping and idempotent export ID.
- **Empty state:** no deliveries produces a true empty export state, not fabricated rows.
- **Error state:** export failure is visible/retryable and does not alter deliveries.
- **Permission failure:** subscriber/worker/anonymous cannot export or read other subscribers; cross-service export is denied.

### State and action rules

Subscription: `active → paused → resumed_or_expired`; delivery: `scheduled → skipped_or_delivered`

- Valid prepaid/manual payment activates/extends `active` under SB-01/SB-05; expiry moves to `resumed_or_expired` with `expired` when no paid period remains.
- Subscriber pause before cutoff: `active → paused`; resume: `paused → resumed_or_expired` with `resumed` and schedule regeneration under SB-03.
- Delivery scheduling creates `scheduled`; skip before cutoff: `scheduled → skipped_or_delivered` with `skipped` and credit effect under SB-02. Delivered is marked by the operator under SB-04.
- Pause/skip after cutoff is rejected unless an operator override with reason is approved; overrides are audited.
- Daily export includes only `scheduled` deliveries for the date/service area, grouped by locality. Skipped/paused/expired records are excluded and counted in the export summary if approved.
- Re-running schedule/export for the same subscription/date/version is idempotent and does not duplicate deliveries or export batches.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| SB-01 | Plan frequency, pricing, delivery days and paid-period activation | Client service operator | **Open — blocker** | M1; blocks F1/F2 |
| SB-02 | Cutoff time/time zone, skip/credit rules and operator override | Client service operator | **Open — blocker** | M1; blocks F3 |
| SB-03 | Pause/resume/expiry, schedule regeneration and credit carry-forward | Client service operator | **Open — blocker** | M1; blocks F3 |
| SB-04 | Delivery status/delivered marking, export fields/grouping and retention | Client service operator | **Open — blocker** | M2; blocks F4 |
| SB-05 | Manual/UPI reference uniqueness, receipt format and duplicate/refund handling | Client service operator + accountant | **Open — blocker** | M1; blocks F2 |
| SB-06 | Locality/service-area limits, subscriber access, representative fixtures and acceptance signatory | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| SB-07 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved plans, cutoff, pause, export, receipts, service-area and acceptance-owner items must be closed before a development prompt is treated as build-ready.
