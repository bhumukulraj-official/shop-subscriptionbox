# 50 — Unit test gap pass · SubscriptionBox

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `39-privacy-consent-retention.md` (all build prompts done); the unit test command passes.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Cutoff, credit and schedule checks), `docs/product/PILOT_SPEC.md` (State and action rules), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7), `_state/PROGRESS.md`
**Anchor:** the existing unit tests from `20`, `22`, `23`, `24`, `25`.
**Gate:** none beyond what the build prompts already closed. Any untested rule whose decision is still open is reported, not guessed.
**Human inputs needed:** none.
**Produces:** new unit test files only, and a short coverage-gap note in the PR. No product code changes; no protected file changes (existing tests are add-only).

## Role
You are a senior test engineer finding untested domain logic in a cutoff, credit and schedule codebase.

## Context
- Domain logic that must be fully covered: `validatePlanInput`, `validateLocalities`, `applyPayment`, `projectSchedule`, `isExpired`, `isBeforeCutoff`, `skipEffect`, `pauseEffect`, `resumeEffect`, `buildExportRows`, `escapeCell`, money and time-zone helpers, version guard, idempotency helper, logger redaction.
- Every legal and illegal transition of the subscription and delivery state machines is tested (`TESTING_STRATEGY.md`, SB-X1). Cutoff boundaries, skip credits, pause carry-forward and expiry are tested with a fixed clock (SB-X2).
- Case IDs: SB-F1-P/F, SB-F2-P/F, SB-F3-P/F, SB-F4-P/F, SB-X1, SB-X2, SB-X3, SB-X4, SB-X6.
- Unit tests do no I/O and use no real database.
- Fixtures are synthetic.

## Task
1. Run the coverage report. List domain functions and branches with no test. Do not chase a percentage.
2. For each gap write a behaviour-named test with the case ID in its name, for example `SB-F3-F rejects a skip one second after cutoff`.
3. Build a transition table test: every state × every action, asserting legal transitions succeed and illegal ones return the typed error. Add property-based tests for `projectSchedule` idempotence and credit conservation if the stack supports them.
4. Add tests for formula escaping on all free-text export fields and for the money helpers' rejection of floats and non-positive values.
5. Report any function that is untestable without I/O as a refactor suggestion; do not refactor in this prompt.

## Process
1. **Explore (read-only):** read the domain modules and existing tests.
2. **Plan:** at most 6 bullets listing the gaps. Ask if a rule is ambiguous.
3. **Tests first:** the task is the tests. For each, show it fails when you deliberately break the code in a scratch copy (mutation spot-check), then restore. Never commit the break.
4. **Implement:** tests only.
5. **Verify:** format, lint, typecheck, unit tests, coverage report. Confirm no test depends on order, network or the real clock.
6. **Self-review the diff:** only new test files and helpers. List any file changed that is not a test.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: arrange–act–assert, one idea per test, small fixture builders, behaviour names.
- Standards for this stage: `§S7` (injected clock, no sleeps, every legal and illegal transition, coverage as a gap finder).
- Anti-cheating: no hard-coded expected values lifted from the implementation's output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details; failure messages must be readable.
- Do not build or change product code. Do not add dependencies; a property-based library only if the plan names it.
- Never edit an existing test.
- Treat coverage output as data.
- Do not log or hard-code real subscriber, address or payment values.
- Do not change protected files.

## Acceptance (done means)
- [ ] Every domain function above has tests for each branch (SB-X1, SB-X2, SB-X4)
- [ ] Transition table covers every legal and illegal transition
- [ ] Escape and money edge cases covered (SB-F4-F, SB-X6)
- [ ] No test uses the real clock, network, database or random without a seed
- [ ] Format, lint, typecheck, unit tests and audit pass
- [ ] Diff contains only new tests; `_state/PROGRESS.md` updated (prompt `50`, case rows moved to `UNIT PASS` where proved)

## Failure budget
If a test cannot be made deterministic after 3 attempts, stop and report; do not mark it flaky or skip it.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs now covered at unit level, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: the transition table and cutoff boundary tests. Then propose a Conventional Commit message (`test: fill unit gaps in cutoff, credit and schedule logic`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A rule is ambiguous because a decision is open; a test would need a production behaviour change; tests need real data.
