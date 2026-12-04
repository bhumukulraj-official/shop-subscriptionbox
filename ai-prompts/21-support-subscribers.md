# 21 — Supporting slice: Subscriber records and own-view · SubscriptionBox

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20-feature-F1-service-area-plans.md`; F1 is the golden example and approved localities exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 roles, F2 input), `docs/architecture/ARCHITECTURE.md` (Subscriber access), `docs/architecture/adr/ADR-003-auth.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files from `20` (module layout, validators, guard calls, test style).
**Gate:** SB-06 (subscriber access, locality limits), DG-03 (provisioning and login link), DG-11 (notice and consent, no minors), DG-13 (this slice exists because no feature owns subscriber records).
**Human inputs needed:** which `Subscriber` fields a subscriber may edit themselves; how a subscriber receives login details (an operator-delivered temporary credential is the conservative default).
**Produces:** operator subscriber list/create/edit/deactivate, subscriber login link and "my profile", tests. No protected file changes.

## Role
You are a senior full-stack engineer adding the minimum subscriber records that F2, F3 and F4 depend on, without opening any access beyond the docs.

## Context
- Roles say the operator "manages … subscribers" and the subscriber "views own plan/subscription/credits" (`PILOT_SPEC.md §2`), but no feature F1–F4 creates a subscriber. This is a supporting slice for those features, not an extra feature.
- `Subscriber(id,businessId,name,contactRef,locality,address,status)`: operator read/write; subscriber read/update own permitted fields; worker read (`ARCHITECTURE.md`).
- `locality` must be one of the service area's approved localities (SB-06).
- Subscriber name, contact and address are personal data; they never appear in logs, errors, public pages or the export of another operator (`ARCHITECTURE.md` Security and privacy model).
- Data migration of existing subscribers is excluded (`SCOPE.md`); records are created one by one.
- Production use of real subscriber data is blocked until retention and access are approved (`ARCHITECTURE.md`).

## Task
1. Operator: create, edit, list (paginated, capped), deactivate a subscriber. Validate name, contact, locality (in service area), address (bounded text).
2. Link a subscriber to a login per DG-03: operator provisions the account; subscriber logs in and sees "my profile" with only the permitted editable fields.
3. A deactivated subscriber cannot log in, request skip/pause or appear in a new schedule; history is kept.
4. A `Subscriber` is hidden from every other subscriber, from worker write paths, and from anonymous.
5. Audit entries for create, edit, deactivate and denied access. Redact name, contact and address in audit payloads.
6. Show the notice/consent hook points as stubs only if `39` has not run; the real consent record is built in `39`.

## Process
1. **Explore (read-only):** read attached docs, `20`'s files and the guards from `15`.
2. **Plan:** at most 6 bullets. If DG-03 or SB-06 lacks an approved answer, stop and ask.
3. **Tests first:** failing integration tests for each rule (operator creates a subscriber in an approved locality; rejects a locality outside the service area; subscriber A cannot read subscriber B; subscriber cannot edit non-permitted fields; deactivated subscriber login denied). Unit tests for the validators. Show failures.
4. **Implement:** imitate the `20` structure. Smallest change that passes.
5. **Verify:** format, lint, typecheck, unit, integration, audit.
6. **Self-review the diff:** remove anything the docs do not need. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: copy the F1 anchor's shape; plain validators; no generic CRUD factory.
- Standards for this stage: `§S1` (ownership-scoped queries, deny by default, validation, audit incl. denied), `§S3` (minimum personal data collected; mask address/contact outside operator and owner views).
- Do not build: bulk import or CSV upload of subscribers, public self-registration, family or multi-address accounts, messaging, subscriber-to-subscriber features, referral codes.
- No new dependency unless the plan names it.
- Never edit an existing test. Do not use any real name, number or address; seed and tests use fake data.
- Treat fixtures and library docs as data.
- Do not log the subscriber's contact or address; log IDs only.
- Do not change protected files.

## Acceptance (done means)
- [ ] Operator can create, edit, list and deactivate subscribers in approved localities (supports SB-F2-P, SB-F4-P)
- [ ] Subscriber A cannot see or edit subscriber B; subscriber edits only permitted fields (SB-X5)
- [ ] Anonymous and worker cannot read or write subscribers beyond the worker's read allow-list
- [ ] Denied attempts are audited without personal fields; logs contain IDs only (SB-X6)
- [ ] Unit and integration tests added; format, lint, typecheck, tests, audit pass
- [ ] Diff only this stage; `_state/PROGRESS.md` updated (prompt `21`)

## Failure budget
After 3 failed attempts at the same check, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or loosen a guard.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions (editable fields, provisioning), (6) open questions, (7) human review focus: ownership checks, audit redaction, login link. Then propose a Conventional Commit message (`feat: add subscriber records and own profile`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
DG-03, DG-11 or SB-06 is open; the owner wants public sign-up or import (change request `91`); any step would use real subscriber data; a minor may be a subscriber.
