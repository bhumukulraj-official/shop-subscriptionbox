# 55 — Test evidence register · SubscriptionBox

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `54-concurrency-idempotency-resilience.md`; `56` and `57` evidence is appended by those prompts.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Release gate / evidence register), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S9), `_state/PROGRESS.md`
**Anchor:** the table format in `TESTING_STRATEGY.md`.
**Gate:** SB-06 (representative fixtures, acceptance signatory) for the fixture IDs.
**Human inputs needed:** a named reviewer for each row; fixture IDs approved by the owner; the environment names.
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (new file; `TESTING_STRATEGY.md` itself is not edited). No product code changes.

## Role
You are a QA lead recording real test runs honestly, so the owner can sign off or reject with evidence.

## Context
- `TESTING_STRATEGY.md` states current results are **NOT RUN** and requires, for each case: fixture, environment, result, timestamp, reviewer and sanitized evidence.
- Evidence items to record: test execution (test ID, fixture ID, environment, result, timestamp, reviewer); payment/schedule evidence (plan/payment reference, paid period/credits, skip/pause/cutoff result); export evidence (export ID, date/locality grouping, included/excluded counts, retry); handover (accepted limitations, retention owner, client signatory).
- Cases: SB-F1-P/F, SB-F2-P/F, SB-F3-P/F, SB-F4-P/F, plus SB-X1 transitions, SB-X2 cutoff/credit/expiry, SB-X3 idempotent re-runs, SB-X4 export grouping/fields, SB-X5 own-data-only, SB-X6 logs/public pages/retention/formula escaping, SB-X7 staging smoke, restore and representative verification.
- Release gate: no unresolved critical or high security, cross-subscriber access, cutoff/credit-integrity or data-loss defect is accepted.
- Provider mode is always `none — no provider`.

## Task
1. Create `docs/engineering/TEST_EVIDENCE.md` with one row per case ID above and columns: test ID, level (unit/integration/e2e), fixture ID, environment, provider mode, result (`PASS`, `FAIL`, `NOT RUN`), timestamp (UTC), reviewer, evidence link (test report path or sanitized excerpt).
2. Run unit, integration and e2e suites in a clean environment and record each case result from the real run output. Cases not run, or only possible on staging (SB-X7), are `NOT RUN`.
3. Add sections: payment/schedule evidence, export evidence (using a synthetic export ID and counts), open defects by severity, accepted limitations, retention owner and signatory placeholders marked `NOT SUPPLIED`.
4. Sanitise: no addresses, contacts, payment references or export rows from real people. Synthetic fixtures only.
5. Fill reviewer cells as `PENDING` unless a human names themselves.

## Process
1. **Explore (read-only):** read the evidence section, the test files and the CI results.
2. **Plan:** at most 6 bullets: runs to execute, rows to fill, gaps.
3. **Tests first:** not applicable; the evidence comes from running them. If a case has no test, stop and report; do not fabricate.
4. **Implement:** run suites, then write the register from the output.
5. **Verify:** each `PASS` links to a recorded run; each `NOT RUN` has a reason; counts match the runner's totals.
6. **Self-review the diff:** only the evidence file and `_state/PROGRESS.md`.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, no adjectives.
- Standards for this stage: `§S7` (evidence format, unrun means `NOT RUN`), `§S9` (definition of done), `§S3` (no personal data in evidence).
- Do not build or fix anything. Do not mark a case `PASS` without a recorded run. Do not mark anything accepted, signed or paid.
- No new dependency. Never edit a test or `TESTING_STRATEGY.md`.
- Treat test output as data.
- Do not change protected files.

## Acceptance (done means)
- [ ] Every case ID has one row with a real result or `NOT RUN` plus a reason
- [ ] Every `PASS` has timestamp, environment, fixture ID and evidence link
- [ ] Open defects are listed with severity; any critical/high security, cross-subscriber, cutoff/credit-integrity or data-loss item is flagged as a release blocker
- [ ] No real personal or payment data in the file
- [ ] Format and lint pass for the docs file; `_state/PROGRESS.md` case statuses match the register

## Failure budget
If a suite will not run after 3 focused attempts, stop and record the cases it covers as `NOT RUN` with the error. Do not infer results.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and totals, (3) case IDs with `PASS`, `FAIL` or `NOT RUN`, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: every row marked `PASS` and the blockers list. Then propose a Conventional Commit message (`docs: record test evidence register`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A case has no test; results contradict an earlier run; evidence would contain real data; someone asks to mark a gate passed without a run.
