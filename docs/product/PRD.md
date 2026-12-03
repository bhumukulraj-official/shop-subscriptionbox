# Product requirements — SubscriptionBox

Status: proposed for client confirmation. Budget envelope: ₹29,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Local subscription services manage daily plans, skips and delivery lists in notebooks and chat. The buyer is one service operator; the buyer pays the studio **₹29,500** and pays hosting directly. Today the operator records prepaid/manual payments, takes skip/pause requests before a cutoff and groups deliveries by locality in a spreadsheet. The job is to manage one service area's daily plans, record prepaid/manual payments, allow cutoff-based skip/pause and export a locality-grouped delivery list. The buyer can show tomorrow's delivery list and a clear subscription/credit trail without auto-debit or route optimization.

## Users and intended result

- **Service operator:** manages plans/service area, subscribers, prepaid/manual payments, skip/pause rules, delivery schedule and exports.
- **Subscriber:** views own plan/subscription/credits, requests skip/pause before cutoff and views own delivery status; cannot edit plans/payments or other subscribers.
- **Worker/service:** computes schedules, cutoff eligibility, credits and delivery projections; cannot approve payments, change plans or override cutoff.
- **Anonymous/public:** no subscriber/payment/schedule/export access; only explicitly published plan fields. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Manage one service area's daily subscription plans, frequencies, prices and approved localities.
2. **F2:** Record prepaid/manual subscription payments and receipts with unique references and paid-period/credit effects.
3. **F3:** Allow subscriber skip/pause before a configurable cutoff, with pause/resume/expiry and auditable credits/overrides.
4. **F4:** Export the daily delivery list grouped by locality, including only active scheduled deliveries with idempotent export IDs.

## Main user journey

The operator configures plans and records a prepaid/manual payment. The subscription activates and deliveries are scheduled. The subscriber skips or pauses before cutoff and the schedule/credits update. The operator exports the selected date grouped by locality. Skipped/paused/expired records are excluded and no auto-debit or route optimization occurs.

Domain lifecycle proposal: subscription `active → paused → resumed_or_expired`; delivery `scheduled → skipped_or_delivered`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove plan/payment/reference rules, cutoff boundaries/time zone, skip/pause/credits/expiry, schedule idempotency and locality export inclusion/exclusion.
- Prove subscribers cannot see others or override cutoff and worker/anonymous cannot record payments or export.
- No automated route optimization, driver app, production auto-debit or multiple-city claim. Agree numeric targets using representative plans/subscribers/dates before acceptance.

## Dependencies and launch constraints

- The client supplies plan frequency/pricing, cutoff/credit rules, pause/resume/expiry, export fields, receipt handling and locality/service-area limits (`PILOT_SPEC.md` §3).
- One service area, one operator, approved plan frequencies/prices, one cutoff/time zone, one delivery-export template and one production environment.
- No automated route optimization, driver app, production auto-debit or multiple cities.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged operator/subscriber access, integer minor-unit money, version guards, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable subscriber/delivery screens. Baseline workload is one service area, not a multi-city logistics platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. SB-01 through SB-06 are unresolved build/acceptance blockers; SB-07 is a commercial gate.
