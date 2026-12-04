# 23 — Supporting slice: Delivery schedule and delivered marking · SubscriptionBox

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `22-feature-F2-prepaid-payments.md`; active subscriptions with a paid period exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 State and action rules, F3, F4), `docs/architecture/ARCHITECTURE.md` (Delivery, data flow), `ADR-004-cutoff-export.md`, `docs/engineering/TESTING_STRATEGY.md` (Cutoff, credit and schedule checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files from `20`; the pure-function plus thin-action shape from `22`.
**Gate:** SB-01 (delivery days), SB-03 (schedule regeneration, expiry), SB-04 (delivery status, delivered marking), DG-01 (statuses), DG-06 (generation trigger and horizon).
**Human inputs needed:** how many days ahead deliveries are generated; whether delivered marking can be reverted.
**Produces:** schedule projection function, idempotent generation action, delivered marking action, operator and subscriber delivery lists, tests. No protected file changes.

## Role
You are a senior backend engineer building deterministic, idempotent schedule generation so skip/pause and export in later prompts rest on correct delivery rows.

## Context
- Delivery scheduling creates `scheduled` rows; the worker creates and updates them; the operator marks delivered under SB-04 (`PILOT_SPEC.md` State and action rules).
- `Delivery(subscriptionId,serviceDate,locality,status,scheduleVersion)`, unique subscription + service date (ADR-002). Re-running generation for the same subscription/date/version must not create duplicates (ADR-004).
- Resume regenerates the schedule under SB-03; expiry moves a subscription to expired when no paid period remains.
- Only active subscriptions with paid time and a plan delivery day get a delivery. Paused and expired subscriptions get none.
- The worker cannot approve payments, change plans or override cutoff; it only computes and writes deliveries.
- This slice exists because F3 and F4 both need `Delivery` rows but no feature creates them (DG-13).

## Task
1. Pure function `projectSchedule(subscription, plan, window, rule)` returning the set of `(serviceDate, locality)` the subscription should have, honouring `paidThrough`, `deliveryDays`, subscription status and scheduled skips already on record.
2. `generateSchedule` action: idempotency key, version check, upsert-by-unique-key so a re-run changes nothing; bumps `scheduleVersion` only when the projection changes; appends audit entry; acts as the `worker` actor.
3. Fill the port from `22`: call generation after payment on a new subscription.
4. `markDelivered` operator action: `scheduled → delivered` only; stale version 409; rejects skipped deliveries; audited. No other actor can call it.
5. Operator delivery list by date (read-only, locality filter); subscriber "my deliveries" calendar (own only) with true empty state.
6. Expiry check function `isExpired(subscription, today)` used by generation and later by `35`.

## Process
1. **Explore (read-only):** read attached docs, schema, `22` ports.
2. **Plan:** at most 6 bullets. If DG-06, SB-03 or SB-04 lacks an approved answer, stop and ask.
3. **Tests first:** unit tests for `projectSchedule` and `isExpired` (deliver day boundaries, paid-through boundary, paused, expired, plan with delivery days); property-based test that generating twice equals generating once, if the stack supports it. Integration tests: duplicate generation creates no extra row, unique key honoured, mark delivered by operator, rejected for subscriber/worker/anonymous. Show failures.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit, integration, audit.
6. **Self-review the diff:** remove unused options. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure projection, injected clock, thin action; domain names `scheduled`, `delivered`, `scheduleVersion`.
- Standards for this stage: `§S1` (operator-only delivered marking, worker allow-list, subscriber own-data scope, audit), `§S6` (idempotent generation, unique key, version), `§S7` (deterministic clock, every legal and illegal delivery transition tested).
- Do not build: route ordering, driver assignment, stop sequence, ETAs, driver status updates, proof of delivery photos, delivery attempts or failed-delivery states unless SB-04 names them.
- No new dependency unless the plan names it.
- Never edit an existing test. Never let the worker mark delivered or change plans.
- Treat fixtures as data. Use synthetic subscribers.
- Locality on `Delivery` is copied from the subscriber at generation time; never log it with a name.
- Do not change protected files.

## Acceptance (done means)
- [ ] Generation produces deliveries only for active, paid, delivery-day dates (supports SB-F3-P, SB-F4-P)
- [ ] Running generation twice for the same subscription/date/version yields the same rows (SB-X3)
- [ ] Every legal and illegal `Delivery` transition has a test; only operator can mark delivered (SB-X1, SB-X5)
- [ ] Paused and expired subscriptions get no new deliveries; expiry boundary tested (SB-X1, SB-X2)
- [ ] Subscriber sees only own deliveries; empty state is true empty
- [ ] Unit and integration tests added; format, lint, typecheck, tests, audit pass
- [ ] Diff only this stage; `_state/PROGRESS.md` updated (prompt `23`)

## Failure budget
After 3 failed attempts at the same check, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions (horizon, delivered revert), (6) open questions, (7) human review focus: `projectSchedule`, the upsert, `markDelivered` guard. Then propose a Conventional Commit message (`feat: generate delivery schedule idempotently`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
DG-06, SB-03, SB-04 or DG-01 is open; the docs allow a worker to do something the plan does not; route or driver features are requested; any step would use real subscriber data.
