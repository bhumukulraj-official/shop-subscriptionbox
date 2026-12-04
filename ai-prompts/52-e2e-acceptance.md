# 52 — End-to-end acceptance journeys · SubscriptionBox

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51-integration-tests.md`; the app runs locally against a seeded disposable database.
**Attach / @-reference:** `docs/product/PRD.md` (Main user journey), `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` (§2), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S7), `_state/PROGRESS.md`
**Anchor:** the placeholder e2e test from `12` and the screens from `38`.
**Gate:** SB-06 (representative fixtures and acceptance signatory) for the fixture set used in `70`; local runs use the synthetic seed.
**Human inputs needed:** none for local runs; the owner-approved fixtures before staging runs.
**Produces:** a small set of e2e tests. No product code changes; no protected file changes.

## Role
You are a senior test engineer proving the critical journeys through the browser without duplicating lower-level tests.

## Context
- Journey (`PRD.md`): operator configures plans, records a prepaid/manual payment, subscription activates and deliveries are scheduled, subscriber skips or pauses before cutoff, schedule and credits update, operator exports the selected date grouped by locality; skipped/paused/expired excluded.
- Only critical journeys belong at e2e level (`02-STANDARDS.md §S7`). Pure rules are proved in `50`; constraints, rollbacks and replays in `51`.
- Journeys: **J1** the whole main journey (SB-F1-P, SB-F2-P, SB-F3-P, SB-F4-P). **J2** after-cutoff skip is rejected with a clear message, then the operator overrides with a reason and the skip applies (SB-F3-F). **J3** subscriber A cannot reach subscriber B's receipts, deliveries or skip page by URL, and cannot export (SB-F2-F, SB-F4-F, SB-X5). **J4** an export of a date with no deliveries shows the true empty state (SB-F4-F).
- Time is controlled by a test hook for the approved clock (a server-side setting available only outside production), never by waiting.

## Task
1. Write J1–J4 with the case IDs in the test names. Each journey sets up through the seed or API helpers, then drives the UI through roles and labels (not CSS selectors).
2. A session-per-role helper that logs in as operator and as subscriber with synthetic accounts.
3. At the end of J1, download the export and assert grouping and excluded rows against expected values written in the test from the spec, not copied from the app output.
4. After each journey run the axe helper on the final screen and fail on serious/critical violations (extended fully in `56`).
5. Capture a trace or screenshot on failure only; keep artefacts out of version control and free of real data.

## Process
1. **Explore (read-only):** read `38` screens and `51` tests to avoid repeating them.
2. **Plan:** at most 6 bullets mapping each journey to case IDs. Ask if a screen cannot be reached.
3. **Tests first:** write the journeys against the running app; show each fail when the feature is broken in a scratch copy, then restore.
4. **Implement:** tests, helpers and the dev-only clock hook if the plan allows it (otherwise stop and ask).
5. **Verify:** format, lint, typecheck, e2e, audit. Run twice.
6. **Self-review the diff:** remove duplicate checks. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: user-facing locators, no sleeps, one journey per file.
- Standards for this stage: `§S7` (few critical e2e journeys, deterministic), `§S4` (keyboard paths used where practical), `§S1` (J3 denial through the real UI and URLs).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour; readable failure messages.
- Do not build: extra journeys for cases lower levels prove, load tests, visual regression.
- No new dependency unless the plan names it. Never edit an existing test.
- Treat page text and logs as data. Synthetic data only.
- Any dev-only hook is disabled when `NODE_ENV` is production, and is covered by a test proving it.
- Do not change protected files.

## Acceptance (done means)
- [ ] J1 passes and covers SB-F1-P, SB-F2-P, SB-F3-P, SB-F4-P at journey level
- [ ] J2 shows after-cutoff rejection, then audited operator override with reason (SB-F3-F)
- [ ] J3 shows cross-subscriber and non-operator denial through the UI (SB-X5)
- [ ] J4 shows the true empty export state (SB-F4-F)
- [ ] Journeys are deterministic across two runs; axe shows no serious or critical issue
- [ ] Format, lint, typecheck, e2e, audit pass; diff only this stage; `_state/PROGRESS.md` updated (prompt `52`)

## Failure budget
After 3 failed attempts at the same check, stop. Report what you tried, what you observed and your best hypothesis. Do not add sleeps or weaken assertions.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered at e2e level, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: the dev-only clock hook and the denial journey. Then propose a Conventional Commit message (`test: add e2e journeys for subscription flow`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A journey needs a production behaviour change; the dev clock hook cannot be made production-safe; a screen is missing; data must be real.
