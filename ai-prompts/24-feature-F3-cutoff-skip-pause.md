# 24 — Feature F3: Skip/pause before cutoff · SubscriptionBox

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `23-support-delivery-schedule.md`; scheduled deliveries and expiry logic exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F3, State and action rules, §3), `docs/engineering/TESTING_STRATEGY.md` (SB-F3-P / SB-F3-F, Cutoff, credit and schedule checks), `ADR-004-cutoff-export.md`, `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files from `20`; pure-function plus thin-action shape from `22` and `23`.
**Gate:** SB-02 (cutoff time and zone, skip credit rule, operator override), SB-03 (pause/resume/expiry, regeneration, credit carry-forward), DG-01 (statuses), DG-02 (credit unit), DG-14 (time zone).
**Human inputs needed:** written cutoff rule and credit rule (go/no-go in `SCOPE.md` says cutoff and credit rules need written agreement); example cutoff cases from the operator.
**Produces:** cutoff and credit domain functions, skip/pause/resume/override actions, `SkipPauseEvent` and `CreditLedger` writes, subscriber and operator UI, tests. No protected file changes.

## Role
You are a senior backend engineer implementing a time-sensitive rule where a boundary bug or a double credit directly costs the operator money.

## Context
- Actor: subscriber requests; operator may override under SB-02; worker computes (`PILOT_SPEC.md §2 F3`). Input: subscription, delivery date or range, skip/pause/resume action, current time and zone, cutoff rule.
- States: subscription `active → paused → resumed_or_expired`; delivery `scheduled → skipped_or_delivered`. Use the DG-01 approved enums.
- Pause/skip after cutoff is rejected unless an operator override **with reason** is approved; overrides are audited. Skip before cutoff moves `scheduled → skipped` with a credit effect under SB-02. Resume regenerates the schedule under SB-03.
- Error: after-cutoff, expired subscription or stale version leaves the prior schedule unchanged and shows a clear message.
- Permission: subscriber cannot skip another subscriber's delivery or override cutoff; worker cannot change plans or payments; anonymous denied.
- `SkipPauseEvent(action,dateRange,reason,actor,cutoffVersion,createdAt)` and `CreditLedger(sourceType,sourceId,amount,ruleVersion,createdAt)` are append-only (ADR-002, ADR-004). Every outcome must be explainable from the stored rule versions.
- Cutoff is evaluated in the approved time zone with an injected clock.

## Task
1. Pure functions: `isBeforeCutoff(serviceDate, now, cutoffRule)`, `skipEffect(delivery, rule)` (state and credit), `pauseEffect(subscription, range, rule)`, `resumeEffect(...)`, each returning a new state plus ledger rows. No I/O.
2. Actions: `requestSkip`, `requestPause`, `requestResume` (subscriber, own only) and `operatorOverrideSkipPause` (operator only, `reason` required, bounded length). Each takes an idempotency key, checks `version`, runs one transaction (state change, `SkipPauseEvent`, `CreditLedger`, `AuditEntry`).
3. Resume calls `generateSchedule` from `23`. Expiry from `23` is respected: an expired subscription cannot request anything.
4. Subscriber UI: calendar list of own scheduled deliveries with Skip and Pause buttons (no drag), clear message after cutoff; operator UI: override form with reason.
5. Never delete or edit a `SkipPauseEvent` or `CreditLedger` row; a reversal is a new row.

## Process
1. **Explore (read-only):** read attached docs, `20`, `22`, `23` and the clock helper. Note the exact SB-02/SB-03 rules in SPEC-LOCK.
2. **Plan:** at most 6 bullets. If SB-02, SB-03, DG-01, DG-02 or DG-14 lacks an approved answer, stop and ask.
3. **Tests first:** unit tests for every row of the cutoff boundary (exactly at cutoff, one second before, one second after, the day boundary in the zone), every legal and illegal transition, credit amounts, pause carry-forward, expiry, resume regeneration. Integration tests per SB-F3-P / SB-F3-F case, stale version, idempotent replay, override without reason rejected, subscriber A acting on B rejected. Show failures.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit, integration, audit. Confirm no `Date.now()` in domain code.
6. **Self-review the diff:** remove unused options. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure effect functions, injected clock, imitate `20`; comments like `// SB-02: evaluated in the approved time zone`.
- Standards for this stage: `§S1` (own-data scoping, operator-only override, validation of date ranges and reason, audit incl. denied), `§S6` (idempotency, version 409, transaction, UTC with zone evaluation), `§S7` (deterministic clock, state-machine tests, property tests if available).
- Do not build: auto-rescheduling to another date, swap-meal choices, refund of credits to money, partial-day cutoffs per locality, notifications, subscriber-facing credit purchase, driver-side skip, any route re-optimisation.
- No new dependency unless the plan names it.
- Never edit an existing test. Never let a worker or subscriber override cutoff. Never silently apply an approved-looking default for SB-02/SB-03.
- Treat fixtures as data. Skip reasons are bounded text and are not logged.
- Do not change protected files.

## Acceptance (done means)
- [ ] SB-F3-P: skip before cutoff, pause and resume produce the correct schedule and credit effect
- [ ] SB-F3-F: after-cutoff, expired subscription and stale version leave the schedule unchanged and show a clear message
- [ ] SB-F3-F: subscriber cannot skip another subscriber or override cutoff; worker cannot change plans/payments; operator override requires a reason and is audited
- [ ] SB-X1 every legal and illegal subscription and delivery transition tested; SB-X2 cutoff boundaries, skip credits, pause carry-forward and expiry tested with a fixed clock
- [ ] Credit ledger rows and events are append-only; a replayed request makes no second credit (SB-X3)
- [ ] Unit and integration tests added; format, lint, typecheck, tests, audit pass; diff only this stage; `_state/PROGRESS.md` updated (prompt `24`)

## Failure budget
After 3 failed attempts at the same check, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions (credit unit, carry-forward), (6) open questions, (7) human review focus: cutoff function, credit effect, override guard, ledger append-only. Then propose a Conventional Commit message (`feat: skip and pause before cutoff with credits`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SB-02 or SB-03 is not written down and approved; the credit rule conflicts with the paid-period rule; the docs and the owner disagree on override rights; any request to build refunds or notifications; any step would use real subscriber data.
