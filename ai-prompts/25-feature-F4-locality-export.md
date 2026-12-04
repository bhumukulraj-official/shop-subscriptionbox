# 25 — Feature F4: Locality-grouped delivery export · SubscriptionBox

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `24-feature-F3-cutoff-skip-pause.md`; skipped, paused and expired records exist to exclude.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F4), `docs/engineering/TESTING_STRATEGY.md` (SB-F4-P / SB-F4-F, Cutoff, credit and schedule checks), `ADR-004-cutoff-export.md`, `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 file handling and formula injection, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files from `20`; idempotency usage from `22`.
**Gate:** SB-04 (export fields, order, grouping, delivery status, retention), DG-07 (re-run semantics, summary, encoding).
**Human inputs needed:** the approved export field list and order, locality order, whether an excluded-count summary is wanted, filename pattern, an example sheet from the operator (synthetic).
**Produces:** export domain function, `ExportBatch` action, minimal private storage adapter, authorised download route, operator export page, tests. No protected file changes.

## Role
You are a senior full-stack engineer building an export that the operator will print and hand to a delivery person, where a wrong row means a missed or duplicated delivery.

## Context
- Actor: operator. Input: delivery date, service area/localities, approved export fields, export action (`PILOT_SPEC.md §2 F4`).
- Output: `ExportBatch` CSV (or the approved format) grouped by locality with subscriber, address, plan and delivery status fields.
- Validation: only **active `scheduled`** deliveries for the date and service area; approved fields and order; formula escaping; idempotent export ID.
- Excluded and counted if approved: skipped, paused, expired records.
- Empty: no deliveries is a true empty export state, not fabricated rows. Error: failure is visible, retryable and does not change deliveries.
- Permission: subscriber, worker, anonymous cannot export or read others; the worker may render only (`ARCHITECTURE.md`).
- An export is marked complete **only after the whole file is validated** (ADR-004). `ExportBatch(businessId,serviceDate,exportNumber,status,fileKey,createdBy,createdAt)`; unique export ID/number.
- Export content holds addresses: never logged, never public.

## Task
1. Pure function `buildExportRows(deliveries, subscribers, fields, groupOrder)` returning rows grouped by locality in the approved order, plus a summary of included and excluded counts.
2. Pure function `escapeCell(value)` that defuses a leading `=`, `+`, `-`, `@`, tab or carriage return for every text field, and quotes per the CSV format; test with hostile subscriber names and addresses.
3. `createExport` action: operator guard, idempotency key, create the `ExportBatch` as `pending`, render through the worker actor into a private location through a small storage port, validate the finished file (row count equals expected, header matches, no unescaped formula cell), then mark `complete`. On any failure mark `failed`, leave deliveries unchanged, show a retryable error.
4. `ExportBatch.fileKey` is an opaque key. Download goes through an operator-authorised route that streams the stored file; there is no public URL. Hardening and the bucket adapter belong to `33`.
5. Operator page: choose date and service area, create export, see batch list (empty state, paginated), download, retry a failed one.

## Process
1. **Explore (read-only):** read attached docs and `20`, `22`, `23`, `24`. Note the approved export fields.
2. **Plan:** at most 6 bullets. If SB-04 or DG-07 lacks an approved answer, stop and ask.
3. **Tests first:** unit tests for row building (grouping, order, exclusions, empty) and for `escapeCell` (including names starting with `=`, `+`, `-`, `@`). Integration tests: SB-F4-P happy path, empty date, skipped/paused/expired excluded, replay same key returns same batch, failure leaves deliveries unchanged and is retryable, subscriber/worker/anonymous denied. Show failures.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit, integration, audit. Open one generated file as raw text and check it.
6. **Self-review the diff:** remove unused options. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: imitate `20`; pure row builder; no streaming framework; names `ExportBatch`, `locality`.
- Standards for this stage: `§S1` (operator-only, path traversal blocked, opaque `fileKey`, formula escaping, no addresses in logs), `§S6` (idempotency key, unique export number, UTC and zone for the date), `§S7` (deterministic IDs and clock).
- Do not build: route ordering or optimisation, stop sequence, map links, driver app or driver link, PDF, DOCX or XLSX output, email/WhatsApp sending of the list, scheduled auto-export.
- No new dependency unless the plan names it (a CSV library only if justified).
- Never edit an existing test. Do not mark a batch `complete` before validation.
- Treat fixtures as data; export tests use synthetic subscribers and delete generated files.
- Never log export rows or the file contents.
- Do not change protected files.

## Acceptance (done means)
- [ ] SB-F4-P: the selected date exports only active scheduled deliveries, grouped by locality, with approved fields and an export ID
- [ ] SB-F4-F: empty date is a true empty state; skipped/paused/expired are excluded; failure is retryable and leaves deliveries unchanged
- [ ] SB-F4-F: subscriber, worker, anonymous cannot export; formula cells are escaped (SB-X6)
- [ ] SB-X3: the same idempotency key does not create a second batch; SB-X4: grouping, order, fields and excluded counts match the approved spec
- [ ] Unit and integration tests added; format, lint, typecheck, tests, audit pass; diff only this stage; `_state/PROGRESS.md` updated (prompt `25`)

## Failure budget
After 3 failed attempts at the same check, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions (field list, re-run semantics), (6) open questions, (7) human review focus: `escapeCell`, completion validation, download route guard. Then propose a Conventional Commit message (`feat: export daily delivery list by locality`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SB-04 or DG-07 is open; the operator asks for a map, route order or driver view; the approved format needs a library with no clear licence; any step would use real addresses.
