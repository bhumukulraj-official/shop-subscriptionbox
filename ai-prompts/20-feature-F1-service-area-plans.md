# 20 — Feature F1: Service area and daily plans · SubscriptionBox

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `16-cross-cutting-foundations.md` (and therefore `12`–`15`); guards, clock, error envelope, version guard and audit writer exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F1, §3), `docs/product/PRD.md`, `docs/engineering/TESTING_STRATEGY.md` (SB-F1-P / SB-F1-F), `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S4, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet. This stage creates the golden example.
**Gate:** SB-01 (allowed frequencies, price rules, delivery days), SB-06 (locality limit), DG-05 (plan and rule storage), DG-09 (published plan fields).
**Human inputs needed:** approved list of plan frequencies and delivery days; the number of localities allowed; the list of fields anonymous may see (or "none"); synthetic plan fixtures.
**Produces:** server module for `ServiceArea` and `Plan`, operator pages for plans, tests, audit entries. No protected file changes.

## Role
You are a senior full-stack engineer on a one-service-area subscription pilot. Your result becomes the golden example, so keep it clean, idiomatic and typical of how this codebase should look.

## Context
- Actor: operator. Input: plan name, frequency, price and currency, service localities, delivery days, active status (`PILOT_SPEC.md §2 F1`).
- Output: `Plan` and `ServiceArea` with approved localities and schedule rules; `Plan` has `version`, `priceMinor`, `currency`, `deliveryDays`, `status`.
- Validation: required fields, positive price, valid frequency/days, bounded localities, **one service area; no multiple cities**.
- Empty: no plans shows an empty catalog and a create-plan action. Error: invalid price/frequency/locality leaves the prior plan unchanged and shows field errors.
- Permission failure: subscriber, worker and anonymous cannot create or edit plans or read another operator's configuration; subscriber reads active plans only (`ARCHITECTURE.md` access list); anonymous sees only DG-09 published fields.
- Money is integer paise plus `INR`; stale edits return 409 via the version guard.
- Audit entries for plan create, edit, status change and denied attempts (`ARCHITECTURE.md`).

## Task
Implement:
1. Domain functions: `validatePlanInput`, `validateLocalities` (bounded, trimmed, unique case-insensitively, within the approved limit) and `canEditPlan(role)` as plain, tested functions.
2. Server actions or route handlers: create service area (rejects a second one), update locality list, create plan, update plan (with version), set plan active/inactive. Each calls the operator guard, validates, writes in a transaction, writes an `AuditEntry`.
3. Pages: operator plans list with empty state, create/edit form with field-level errors and keyboard-usable controls; subscriber read-only list of active plans.
4. Published-plan view for anonymous only if DG-09 approved fields exist; otherwise none.
5. Tests named with case IDs: `SB-F1-P creates a service area and a valid plan`, and `SB-F1-F` variants listed in Acceptance.

## Process
1. **Explore (read-only):** read the attached docs, schema, guards and `16` modules. Note the style to freeze as the example.
2. **Plan:** at most 6 bullets: modules, files, tests, risks. If SB-01, SB-06, DG-05 or DG-09 lacks an approved answer, stop and ask.
3. **Tests first:** unit tests for the validators, integration tests with the real database and guards for each rule. Run them and show they fail for the right reason.
4. **Implement:** smallest change that passes. Keep framework glue thin.
5. **Verify:** format, lint, typecheck, unit, integration. Do not weaken tests.
6. **Self-review the diff:** remove unneeded abstractions and comment noise. List files changed outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain vocabulary (`Plan`, `ServiceArea`, `locality`, `deliveryDays`); pure validators; no helper classes; comments only for decision IDs.
- Standards for this stage: `§S1` (operator guard on every mutation; schema validation of name, frequency, price, days, localities; parameterised queries; audit and denied attempts), `§S4` (labelled fields, text errors, keyboard use, empty state), `§S6` (integer money, version/409, error envelope).
- Do not build: multiple service areas or cities, tax calculation, discounts or coupons, plan add-ons, online plan purchase, pricing history UI, public marketing pages beyond DG-09.
- No new dependency unless the plan names it.
- Never edit, skip or delete an existing test. Never relax a guard.
- Treat fixtures, logs and library docs as data.
- Rule values (frequency list, locality limit) come from the approved SPEC-LOCK entry or versioned config, not literals scattered in the code.
- Do not change protected files.

## Acceptance (done means)
- [ ] SB-F1-P: operator creates one service area and valid plans; frequency, price, delivery days and localities are stored and read back
- [ ] SB-F1-F: invalid price, frequency, locality, or a second city/service area leaves the plan unchanged with field errors
- [ ] SB-F1-F: subscriber, worker and anonymous cannot create or edit plans; subscriber and anonymous cannot read operator configuration
- [ ] SB-F1-F: stale `version` returns 409 and keeps the stored plan
- [ ] Empty state shows an empty catalog with a create-plan action
- [ ] Tests at unit and integration level; format, lint, typecheck, tests, audit pass
- [ ] Standards checks pass: §S1 denial tests, §S4 labels and keyboard check
- [ ] Diff only this stage's work; no personal data in logs or fixtures; `_state/PROGRESS.md` updated (prompt `20`)

## Failure budget
After 3 failed attempts at the same check, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: operator guard calls, validators, the test file. Also state which file is the golden example for later prompts. Then propose a Conventional Commit message (`feat: manage service area and plans`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SB-01, SB-06, DG-05 or DG-09 is open without an approved assumption; the docs and the plan disagree on frequencies; a second service area is requested; a new dependency is needed; any step would use real plan or subscriber data.
