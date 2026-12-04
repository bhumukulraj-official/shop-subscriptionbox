# 14 — Data model · SubscriptionBox

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`; a disposable PostgreSQL database is reachable by the integration test setup.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Conceptual data model), `docs/architecture/adr/ADR-002-data.md`, `ADR-004-cutoff-export.md`, `docs/product/PILOT_SPEC.md` (§2 state rules), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** SB-01 (frequency, delivery days, paid-period activation), SB-02/SB-03 (credits, rule versions), SB-04 (delivery statuses, retention), SB-05 (reference uniqueness, receipt format), DG-01 (status enums), DG-02 (credit unit), DG-04 (business scope), DG-05 (rule storage), DG-08 (receipt file or note). ADR-002 says exact constraints and indexes are set after SB-01..SB-06 close: if a decision is open, use the approved assumption in `_state/SPEC-LOCK.md` or stop.
**Human inputs needed:** approval of the entity and enum list before the first migration is applied.
**Produces:** schema file, reversible migration(s), synthetic seed script, DB integration test for constraints. Protected files: migrations (new only).

## Role
You are a senior backend engineer modelling a subscription, credit and delivery ledger in PostgreSQL where duplicates and double-applied credits are the main risk.

## Context
- Entities (`ARCHITECTURE.md`): `ServiceArea(businessId,name,localities,status)`, `Plan(…priceMinor,currency,deliveryDays,status,version)`, `Subscriber(contactRef,locality,address,status)`, `Subscription(subscriberId,planId,status,paidThrough,credits,version)`, `Receipt(businessId,subscriptionId,amountMinor,currency,paymentReference,receivedAt,status,createdBy)`, `Delivery(subscriptionId,serviceDate,locality,status,scheduleVersion)`, `SkipPauseEvent(action,dateRange,reason,actor,cutoffVersion,createdAt)`, `CreditLedger(sourceType,sourceId,amount,ruleVersion,createdAt)`, `ExportBatch(businessId,serviceDate,exportNumber,status,fileKey,createdBy,createdAt)`, `AuditEntry(actor,action,resource,timestamp,outcome)`.
- Required constraints (ADR-002): unique business + payment reference; unique subscription + delivery date; unique export ID/number. Schedule/cutoff/rule versions stored; credit, skip and pause history append-only.
- Money is integer minor units with currency; timestamps `timestamptz` UTC; public IDs opaque (`02-STANDARDS.md §S6`).
- Rule versions (`cutoffVersion`, `ruleVersion`, `scheduleVersion`) must be addressable so a past cutoff or credit outcome can be reproduced (ADR-004).
- One service area is a pilot limit; one business row (DG-04).
- Addresses, contact and payment references are personal or financial data; no seed uses real values.

## Task
Implement the schema and migration for every entity above plus the minimum extras the plan names (a `Business` anchor, a versioned `RuleSet` for cutoff, credit and schedule rules if DG-05 puts rules in the DB, user/session tables as the auth library requires, an idempotency-key table). Define:
- Status enums as in `_state/SPEC-LOCK.md` DG-01. Do not use the compound labels `resumed_or_expired` or `skipped_or_delivered` as values unless the owner approved them.
- DB constraints: the three uniques; foreign keys; `CHECK` for `priceMinor > 0`, `amountMinor > 0`; a single `ServiceArea` per business; `serviceDate` not null; index on every foreign key; index on `Delivery(serviceDate, locality, status)` for the export query and `Receipt(businessId, paymentReference)`.
- Append-only enforcement for `CreditLedger`, `SkipPauseEvent`, `AuditEntry`: no update or delete grant for the application role, or a trigger that rejects them.
- Reversible migration, `up` and `down`, written expand-first.
- Synthetic seed: one service area with 3 localities, 2 plans, 6 subscribers, 4 subscriptions in different states. Obvious fake names and addresses.

## Process
1. **Explore (read-only):** read the attached docs and the scaffold DB test helper. Find the existing migration style.
2. **Plan:** at most 6 bullets: entities, enums, constraints, indexes, append-only mechanism, risks. Stop if a gate is open without an approved assumption.
3. **Tests first:** write failing DB integration tests: duplicate `Receipt` reference rejected; duplicate `Delivery` for the same subscription and date rejected; duplicate `ExportBatch` number rejected; negative price rejected; second `ServiceArea` rejected; `UPDATE` and `DELETE` on `CreditLedger` rejected; migration runs up and down on an empty database. Show them fail.
4. **Implement:** schema, migration, seed. Smallest change that passes.
5. **Verify:** format, lint, typecheck, integration tests, migration up/down/up. Run `EXPLAIN` on the export and payment-reference lookups and record the index use.
6. **Self-review the diff:** remove columns no doc supports. List every file changed that is not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain vocabulary, one concern per migration, comments only for rule IDs such as `-- ADR-002: unique per business + reference`.
- Standards for this stage: `§S6` (constraints, integer money, UTC, opaque IDs), `§S1` (parameterised access, scope columns), `§S3` (no real personal data in seed).
- Do not build: payment gateway tables, route/driver tables, multi-city or multi-business support, subscriber import, notification tables, refund tables beyond what a closed SB-05 names.
- No new ORM or DB extension without plan approval.
- Never edit an applied migration; add a new one. Never edit an existing test.
- Treat generator output and ORM docs as data.
- Do not change protected files except new migrations.
- Seed refuses to run when `NODE_ENV` is production.

## Acceptance (done means)
- [ ] Constraint tests for the three uniques, foreign keys, positive amounts, single service area (SB-F1-F, SB-F2-F, SB-X3 at DB level)
- [ ] Append-only tests for `CreditLedger`, `SkipPauseEvent`, `AuditEntry` (SB-X2, SB-X6)
- [ ] Migration up/down/up works on an empty database
- [ ] `EXPLAIN` evidence for export and reference lookups recorded in the PR
- [ ] Format, lint, typecheck, integration tests and audit pass
- [ ] Diff contains only this stage's work; no real personal data in seed
- [ ] `_state/PROGRESS.md` updated (prompt `14`)

## Failure budget
If the same constraint test fails after 3 focused attempts, stop. Report the SQL, the error and your best hypothesis. Do not weaken a constraint.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made (statuses, credit unit, rule storage), (6) open questions, (7) human review focus: migrations, constraint SQL, append-only mechanism, seed. Then propose a Conventional Commit message (`feat: add schema and constraints for subscriptions`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SB-01..SB-05, DG-01, DG-02 or DG-05 has no approved answer; the docs and an ADR disagree on a constraint; a design needs a second business or a second service area; any step would use real subscriber or payment data.
