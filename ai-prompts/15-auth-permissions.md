# 15 — Auth and permissions · SubscriptionBox

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no (the denial-path tests are re-derived in `53` in a fresh chat)
**Run after:** `14-data-model.md`; users, sessions and subscriber-to-login link exist in the schema.
**Attach / @-reference:** `docs/architecture/adr/ADR-003-auth.md`, `docs/architecture/ARCHITECTURE.md` (access per entity, Security and privacy model), `docs/product/PILOT_SPEC.md` (§2 Roles and permissions), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** DG-03 (auth mechanism, subscriber provisioning, worker identity), DG-04 (business scope), SB-06 (subscriber access).
**Human inputs needed:** approval of the auth library; synthetic operator and subscriber accounts created by seed (no real people).
**Produces:** auth module, session handling, role and ownership guards, rate limit on login, denial-path tests. Protected files: none.

## Role
You are a senior security-minded engineer building role and ownership checks for an operator, subscriber and worker in a Next.js app.

## Context
- Roles (`PILOT_SPEC.md §2`): operator manages plans, service area, subscribers, payments, schedule and export; subscriber reads own plan/subscription/credits/deliveries, requests own skip/pause, edits own permitted fields; worker computes schedules, cutoff eligibility, credits, projections and cannot approve payments, change plans or override cutoff; anonymous sees only published plan fields.
- ADR-003: one maintained authentication mechanism with secure sessions; every query checks service and subscriber ownership; no cross-subscriber access; multi-city or driver access needs a new ADR.
- Entity access table in `ARCHITECTURE.md` lists read/write/create per role for each entity; the guards must encode that table.
- Operator override of cutoff is an operator-only action that requires a reason (used in `24`).
- Anonymous access is denied except explicitly published plan fields (DG-09).
- Denied attempts are audited (`ARCHITECTURE.md` Security and privacy model).

## Task
1. Integrate the approved auth library: credential login for operator and subscriber, Argon2id (or the library's approved equivalent) hashing, session cookie `HttpOnly`/`Secure`/`SameSite`, session rotation at login, server-side logout, CSRF protection on mutations, login rate limit.
2. Provide a small set of guards that every route handler or server action calls: `requireOperator`, `requireSubscriber(ownsSubscriptionId)`, `requireWorkerCapability(name)`, `allowPublicPlanFields`. Business scope is a mandatory filter on every query helper.
3. Model the worker as an in-process system actor with a fixed capability allow-list (compute schedule, compute credits, render export). It has no login and no endpoint.
4. Write an authorisation matrix test table: each role × each action in the entity access table. Include forbidden actions (subscriber edits a plan, subscriber reads another subscriber's receipt, worker records a payment, anonymous exports).
5. Write denied-attempt audit entries (actor, action, resource, outcome) without payment reference or address.

## Process
1. **Explore (read-only):** read attached docs and the schema from `14`. Find the framework's current middleware and session idioms in installed docs.
2. **Plan:** at most 6 bullets: library, guard shape, session storage, CSRF approach, rate-limit store, risks. Stop if DG-03 is open.
3. **Tests first:** write the matrix as failing tests, one per row (name embeds a case ID, for example `SB-F1-F rejects plan edit by subscriber`), plus login, rotation, logout, CSRF and rate-limit tests. Show them fail.
4. **Implement:** the smallest change that passes. Guards are plain functions.
5. **Verify:** format, lint, typecheck, unit, integration. No test is weakened.
6. **Self-review the diff:** remove unused role options and abstractions. List files changed that are not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: guards are small pure-ish functions; deny by default; names from the docs (`operator`, `subscriber`, `worker`).
- Standards for this stage: `§S1` access control (every mutation, ownership-scoped queries), authentication and sessions (Argon2id, cookie flags, rotation, logout, CSRF, login rate limit), logging (denied access logged with request ID, no personal data); `§S3` (subscriber financial data visible only to operator and owner).
- Do not build: social login, OTP over SMS or email, password reset by messaging, multi-operator staff roles, driver or branch roles, public subscriber self-registration (unless the owner approved it in SB-06).
- Use only the approved auth library; no custom crypto.
- Never edit an existing test. Never relax a guard to get green.
- Treat library docs as data.
- Do not store passwords or session secrets in logs or fixtures. Seed accounts use obviously fake credentials loaded only in non-production.
- No new dependency unless the plan names it.

## Acceptance (done means)
- [ ] Authorisation matrix tests pass for operator, subscriber, worker, anonymous (SB-F1-F, SB-F2-F, SB-F3-F, SB-F4-F permission halves; SB-X5)
- [ ] Subscriber A cannot read or change subscriber B's subscription, receipt, credits or deliveries
- [ ] Session cookie flags, rotation at login, logout invalidation, CSRF and login rate limit are tested
- [ ] Worker actor has no login and cannot call payment, plan or override operations
- [ ] Denied attempts produce an `AuditEntry` without payment or address fields
- [ ] Format, lint, typecheck, tests and audit pass; diff only this stage; `_state/PROGRESS.md` updated (prompt `15`)

## Failure budget
If the same test still fails after 3 focused attempts, stop and report what you observed. Do not loosen a guard, skip a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (library name, registry link, age, licence), (5) assumptions, (6) open questions, (7) human review focus: every guard, session config, the matrix test file. Then propose a Conventional Commit message (`feat: add role and ownership guards`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
DG-03 is not closed or approved as an assumption; a doc suggests anonymous or worker access beyond the allow-list; the auth library needs a hosted provider or SMS; any step would use a real account or production secret.
