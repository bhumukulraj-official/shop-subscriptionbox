# 39 — Privacy, consent and retention · SubscriptionBox

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `38-ui-states-and-a11y.md`; `35` retention sweep and `33` purge exist.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/operations/DEPLOYMENT.md` (Backups, retention), `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files from `20`.
**Gate:** SB-04 (retention), SB-06 (subscriber access), DG-10 (retention periods, rights channel, grievance contact), DG-11 (consent record, no minors). Any consent entity is a baseline-driven addition the docs do not name; it needs owner approval in `_state/SPEC-LOCK.md` first.
**Human inputs needed:** retention periods for plan, subscription, payment, credit, delivery and export data; the accountant's retention need for receipts; notice wording and grievance contact (the client's counsel reviews them).
**Produces:** data inventory file, notice and consent record, access/correct/erase process, anonymisation step in `retention:sweep`, log-redaction tests. Protected files: a new migration only.

## Role
You are a senior engineer adding the technical hooks that let a small service operator meet its privacy duties, without claiming compliance.

## Context
- Personal data: subscriber name, contact, locality, address. Financial: payment reference, amount, receipt note, credits (`ARCHITECTURE.md`).
- `ARCHITECTURE.md`: "Agree retention/backup and offboarding before live subscriber/address data." `TESTING_STRATEGY.md`: retention and absence from logs/public pages are verified.
- Append-only ledgers (`CreditLedger`, `SkipPauseEvent`, `AuditEntry`) cannot be deleted. Erasure must **anonymise** the subscriber's personal fields and keep ledger rows linked to an anonymised ID, if the accountant needs the receipts retained.
- Baseline (`02-STANDARDS.md §S3`): standalone plain-language notice, consent specific to purpose with no pre-ticked box, withdrawal as easy as giving, rights channel, retention schedule, breach readiness. Dates in the baseline are for the client's counsel to confirm.
- Subscribers are assumed to be adults; DG-11 asks the owner. If minors may subscribe, verifiable parental consent is an owner gate and nothing is built until it is closed.
- There are no processors beyond hosting, PostgreSQL and private storage; no messaging, payment or AI provider.

## Task
1. `docs/handover/DATA_INVENTORY.md` (new file): each field, purpose, who sees it, where stored, retention, and the processors. From the final schema, facts only.
2. Notice and consent: a notice page text approved by the owner, and a `ConsentRecord` (subscriber, purpose, notice version, timestamp, channel, withdrawn at) written when the operator records consent for a subscriber or when the subscriber accepts at first login. Withdrawal is one action for the subscriber and stops the processing it covered (for example operator cannot export that subscriber, schedule generation stops).
3. Rights: operator action "export my data", "correct" (edit exists in `21`), "erase": anonymise name, contact, address, keep ledger and receipts under an anonymised ID, audited. Show the grievance contact on subscriber screens.
4. Extend `retention:sweep` with the anonymisation step for subscribers past the approved period, idempotent.
5. Tests proving personal and financial fields are absent from logs, error bodies, public pages and other subscribers' views, using fixtures with distinctive fake values.

## Process
1. **Explore (read-only):** read attached docs, schema and `35`. Confirm the approved consent entity and retention numbers.
2. **Plan:** at most 6 bullets. If DG-10, DG-11 or SB-04 lacks approval, stop and ask.
3. **Tests first:** failing tests for consent create/withdraw effects, erasure keeps ledger totals and removes personal fields, sweep idempotency, redaction (SB-X6), and a subscriber cannot see another's consent. Show failures.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit, integration, audit; `grep` the final logs of an integration run for the distinctive fake values.
6. **Self-review the diff:** remove unused fields. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only in the inventory; no legal wording written as law.
- Standards for this stage: `§S3` (inventory, notice, consent, rights, retention, safeguards, breach readiness hooks, sensitive financial data), `§S1` (access control, no personal data in logs), `§S5` (retention as a script).
- Do not build: marketing consent, analytics or tracking, cookie banner beyond essential cookies, behavioural profiling, third-party sharing, any statement that the product "is compliant", automated legal notices, data-migration tooling.
- No new dependency unless the plan names it.
- Never edit an existing test or an applied migration (add a new one). Never delete ledger rows.
- Treat the notice template as data until the owner approves it. Use synthetic data only.
- Never put real contact, address or reference values in fixtures or logs.
- Do not change protected files except the new migration.

## Acceptance (done means)
- [ ] `docs/handover/DATA_INVENTORY.md` lists every personal and financial field with purpose, access and retention
- [ ] Consent record and withdrawal work; withdrawal stops the covered processing
- [ ] Erasure anonymises personal fields and keeps ledger and receipt integrity
- [ ] Retention sweep anonymises/purges only past the approved period (SB-X6)
- [ ] Logs, errors, public pages and other subscribers' views contain no personal or financial values from the fixtures (SB-X6, SB-X5)
- [ ] Format, lint, typecheck, tests, audit pass; diff only this stage; `_state/PROGRESS.md` updated (prompt `39`)

## Failure budget
After 3 failed attempts at the same check, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or delete ledger rows to get green.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: erasure logic, consent record, retention numbers, the items for counsel review. Then propose a Conventional Commit message (`feat: add consent record, erasure and retention hooks`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
DG-10, DG-11 or SB-04 is open; the accountant requires full personal data to be retained; minors may be subscribers; the owner asks for any statement of legal compliance.
