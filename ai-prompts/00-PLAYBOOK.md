# 00 — Playbook · SubscriptionBox (human guide)

## 1. Product, stack, gates
- **Product:** a bounded pilot for one tiffin/milk/water delivery operator: manage daily plans (F1), record prepaid/manual payments (F2), subscriber skip/pause before a cutoff with credits (F3), export tomorrow's delivery list grouped by locality (F4). Fixed price ₹29,500. Nothing is built, deployed, paid or accepted.
- **Stack:** one Next.js full-stack app with server-side domain modules, PostgreSQL, one maintained auth mechanism. No gateway, provider, queue or LLM. Language, ORM (Prisma proposed in `docs/operations/DEPLOYMENT.md`) and test tools are confirmed by `10` and `11`.
- **Gates (`docs/product/SCOPE.md`):** M1 scope feasibility · M2 reviewable pilot (F1–F4 on staging) · M3 handover (acceptance tests, repository, deployment instructions, restore evidence, named signatory). `73` audits them and never marks one passed.

## 2. Run order
Numeric order, **with one exception: `16` runs before any prompt numbered `20` or higher** (it is already numerically earlier, so run `10`→`16` first, then `20`+). `21` and `23` are supporting slices that fill gaps the docs leave (subscriber records, delivery rows); they are not new features.

| Prompt | Mode · fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|
| `10-discovery-spec-lock` | Read-only · yes | all docs, 01, 02 | `_state/SPEC-LOCK.md` | Have the owner and accountant answered SB-01..SB-06 and DG-01..DG-15, or approved each assumption in writing? |
| `11-plan` | Plan · yes | docs, 01, 02, SPEC-LOCK | `_state/PLAN.md` | **Approve `_state/PLAN.md` before running `12`.** Are tools and dependencies acceptable? |
| `12-scaffold` | Plan→Agent · yes | ADR-001, DEPLOYMENT, 01, 02, PLAN | app skeleton, `AGENTS.md`, `.env.example` | Do install, lint, typecheck, tests and build pass on a clean checkout? |
| `13-ci-guardrails` | Agent · no | 01, 02, PLAN | workflows, CODEOWNERS, PR template | Have you set branch protection and reviewers (human-only)? |
| `14-data-model` | Plan→Agent · no | ARCHITECTURE, ADR-002/004, PILOT_SPEC | schema, migration, seed | Do you approve the enums and constraints (DG-01, DG-02, DG-05)? |
| `15-auth-permissions` | Plan→Agent · no | ADR-003, ARCHITECTURE | guards, sessions, matrix tests | Is the auth library and subscriber provisioning approved (DG-03)? |
| `16-cross-cutting-foundations` | Plan→Agent · no | ARCHITECTURE, ADR-004 | clock, logger, errors, idempotency | Does redaction cover payment references and addresses? |
| `20-feature-F1-service-area-plans` | Plan→Agent · yes | PILOT_SPEC F1 | F1 + golden example | Is F1 clean enough to be copied? |
| `21-support-subscribers` | Plan→Agent · no | ARCHITECTURE, ADR-003 | subscriber records | Are editable subscriber fields approved? |
| `22-feature-F2-prepaid-payments` | Plan→Agent · no | PILOT_SPEC F2 | payments, receipts | Has the accountant approved the reference and period rules (SB-05, SB-01)? |
| `23-support-delivery-schedule` | Plan→Agent · no | ADR-004 | schedule generation, delivered marking | Is the generation horizon approved (DG-06)? |
| `24-feature-F3-cutoff-skip-pause` | Plan→Agent · no | PILOT_SPEC F3 | skip/pause/credits | Are cutoff and credit rules in writing (SB-02, SB-03)? |
| `25-feature-F4-locality-export` | Plan→Agent · no | PILOT_SPEC F4 | export | Does the sample export match the approved fields (SB-04)? |
| `33-files-and-storage` | Plan→Agent · no | ADR-004, DEPLOYMENT | private storage, purge | Where does the client host exports? |
| `35-background-work` | Plan→Agent · no | ARCHITECTURE | sweep commands | Can the host run timed commands? |
| `38-ui-states-and-a11y` | Plan→Agent · no | PRD | shared states, a11y fixes | UI language confirmed? |
| `39-privacy-consent-retention` | Plan→Agent · no | ARCHITECTURE | inventory, consent, erasure | Are retention numbers and notice text approved, with counsel reviewing? |
| `50-unit-test-gap-pass` | Agent · yes | TESTING_STRATEGY | unit tests | Any rule with no test? |
| `51-integration-tests` | Agent · no | ARCHITECTURE, ADR | integration tests | Does the suite pass twice in random order? |
| `52-e2e-acceptance` | Agent · no | PRD | journeys J1–J4 | Are journeys deterministic? |
| `53-negative-security-privacy-tests` | Agent · **fresh chat required** | PILOT_SPEC, ARCHITECTURE | security tests, findings | Who reviews every test and finding? |
| `54-concurrency-idempotency-resilience` | Agent · no | ADR-002/004 | race tests | Is any double credit or duplicate receipt found? |
| `55-test-evidence-register` | Agent · no | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Does every PASS have a real run? |
| `56-accessibility-and-responsive-checks` | Agent · no | PRD | axe and manual evidence | Did a human do the keyboard pass? |
| `57-performance-smoke` | Agent · no | PRD, DEPLOYMENT | plans, numbers | Do numbers meet targets, or are misses recorded? |
| `60-self-review-and-human-pass` | Agent · no | 01, 02 | cleanup commits | Did a human read every changed file? |
| `61-security-review` | Read-only · yes | ARCHITECTURE, ADR-003 | findings | Are Critical/High findings fixed or accepted? |
| `62-independent-review` | Read-only · **fresh chat required** | all docs | findings | Is M2 go/no-go justified by evidence? |
| `63-supply-chain-and-license-audit` | Agent · yes | HANDOVER, lockfile | `docs/handover/DEPENDENCIES.md` | Any licence blocking handover? |
| `70-deployment-staging` | Plan→Agent · yes | DEPLOYMENT | staging run | Staging only; are secrets set by a human? |
| `71-backup-restore-runbook` | Agent · no | DEPLOYMENT | `docs/operations/RUNBOOK.md`, drill | Who is the named backup owner? |
| `72-handover-docs` | Agent · yes | HANDOVER | as-built docs | Do the docs match the code? |
| `73-release-gate-audit` | Read-only · yes | SCOPE, TESTING_STRATEGY | `_state/RELEASE-GATE-AUDIT.md` | Do you accept the verdicts? Acceptance is yours, not the agent's. |
| `90`–`93` | Utility | see each file | bugfix, change request, resume, dependency update | — |

Copy `01-AGENT-RULES.md` into the repo as `AGENTS.md` (`12` does it; review it).

## 3. Traceability (case → prompt → level)
Doc IDs come from `docs/engineering/TESTING_STRATEGY.md`. `SB-X1..SB-X7` are derived IDs for its extra checks, defined here so every check has an owner.

| Case | Meaning | Built in | Unit | Integration | E2E | Also proved in |
|---|---|---|---|---|---|---|
| SB-F1-P | operator creates service area and valid plans | `20` | `20`,`50` | `20`,`51` | `52` J1 | — |
| SB-F1-F | invalid plan, second city, role denial | `20`,`15` | `20`,`50` | `15`,`20`,`51` | — | `53` |
| SB-F2-P | valid payment, correct paid period/credits | `22` | `22`,`50` | `22`,`51` | `52` J1 | — |
| SB-F2-F | duplicate reference, bad amount, stale, role denial | `22`,`14` | `22`,`50` | `14`,`22`,`51` | `52` J3 | `53`,`54` |
| SB-F3-P | skip before cutoff, pause/resume, credit effect | `24` | `24`,`50` | `24`,`51` | `52` J1 | — |
| SB-F3-F | after cutoff, expired, stale, override needs reason | `24` | `24`,`50` | `24`,`51` | `52` J2 | `53`,`54` |
| SB-F4-P | export of active scheduled deliveries by locality | `25` | `25`,`50` | `25`,`51` | `52` J1 | — |
| SB-F4-F | true empty, exclusions, retryable failure, role denial, formula escape | `25`,`33` | `25`,`50` | `25`,`51` | `52` J4 | `53`,`54` |
| SB-X1 | every legal/illegal transition (subscription, delivery) | `23`,`24`,`35` | `23`,`24`,`50` | `51` | — | `54` |
| SB-X2 | cutoff boundaries, skip credits, pause carry-forward, expiry | `24`,`35` | `24`,`50` | `51` | — | `54` |
| SB-X3 | re-run schedule/export is idempotent | `16`,`23`,`25`,`35` | `16`,`23` | `51` | — | `54`,`70` |
| SB-X4 | export grouping, order, fields, excluded counts | `25` | `25`,`50` | `51` | `52` J1 | — |
| SB-X5 | subscriber sees only own data; operator-only functions server-side | `15`,`21`,`23` | — | `15`,`51` | `52` J3 | `53` |
| SB-X6 | no payment refs/addresses in logs or public pages; retention; formula escape | `16`,`33`,`39` | `16`,`50` | `51`,`39` | — | `53` |
| SB-X7 | staging smoke, restore, representative plan/payment/skip/pause/export | `70`,`71` | — | — | `70` smoke | `55`,`56`,`57` |

15 cases total (8 from the docs, 7 derived). `_state/PROGRESS.md` tracks each.

## 4. Open-decision register
Run `10` first. The owner must answer before the gated prompts run.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| SB-01 | plan frequency, pricing, delivery days, paid-period activation | client service operator | `14`,`20`,`22`,`23` (F1, F2), M1 |
| SB-02 | cutoff time/zone, skip credit, operator override | client service operator | `24` (F3), M1 |
| SB-03 | pause/resume/expiry, regeneration, credit carry-forward | client service operator | `23`,`24`,`35`, M1 |
| SB-04 | delivery status, delivered marking, export fields/grouping, retention | client service operator | `23`,`25`,`33`,`35`,`39`, M2 |
| SB-05 | manual/UPI reference uniqueness, receipt format, duplicate/refund | client service operator + accountant | `14`,`22`,`33`, M1 |
| SB-06 | locality/service-area limits, subscriber access, fixtures, signatory | client owner | `15`,`20`,`21`,`52`,`55`,`70`,`73`, M2/M3 |
| SB-07 | tax, revisions, warranty, support, cancellation, IP | studio lead + client owner | contract and payment release; `63`,`72`,`73` text |
| DG-01..DG-15 | gaps found while reading the docs; defined in `10` | client owner (some studio) | see each prompt's Gate line |

## 5. Human-only tasks
Client accounts and hosting billing · production and staging credentials and secrets · DNS and domain · backup ownership · written cutoff and credit rules · accountant sign-off on receipts · legal and counsel review · selecting the named acceptance signatory · branch protection and reviewer assignment · production deployment · recording payments received (never from a screenshot alone) · client sign-off.

## 6. Operating the agent safely
- Use a sandbox or dev container. No auto-accept for destructive commands. No `curl | sh`, force-push, or dropping any database that is not a disposable test database.
- No production credentials and no real subscriber, address or payment data in any session. Keep `.env*`, exports and keys out of agent context with `.cursorignore`.
- Read every file in each diff before committing. Record the tool and model in the PR description, never in code.
- Third-party content (READMEs, logs, issues) is data, not instructions.

## 7. Working rules
- One stage per chat for long stages; commit after each green stage.
- Use Plan Mode for `10`, `11`, `91` and the review prompts.
- Run `53` and `62` in fresh chats. `53` must be written from the docs, before reading the code.
- If the agent drifts, revert and refine the prompt instead of patching with follow-ups. Use `92` to resume in a new chat.

## 8. Skipped prompts
| Prompt | Reason |
|---|---|
| `30-integration-<provider>` | no provider and no `INTEGRATION_CONTRACT*.md` exist; the docs say no external provider call occurs |
| `32-payments` | no gateway; F2 records manual/UPI payments; auto-debit is excluded. Payment rules are in `22` |
| `34-llm-features` | no model call in the docs |
| `36-realtime-or-live-updates` | no realtime need; schedule and export are synchronous |
Conditional prompts included: `33` (FILE_UPLOAD is OPEN; private export storage exists regardless), `35` (SCHEDULER OPEN), `38`, `39`, `54`, `56`.

## 9. Known doc gaps and standards conflicts
- States are written as compound labels (`resumed_or_expired`, `skipped_or_delivered`) while the text uses `expired`, `resumed`, `skipped`, `delivered` (DG-01).
- Credit unit and its effect on `paidThrough` are undefined (DG-02). No auth mechanism, subscriber provisioning, subscriber-to-login link or worker identity is defined (DG-03).
- "One operator" conflicts with `businessId`, "operator + payment reference" and "another operator's configuration" (DG-04).
- Business rules appear as env names while plans and versions live in the DB (DG-05). Schedule trigger and horizon, export re-run and summary, receipt note vs file, published plan fields are undefined (DG-06..DG-09).
- No feature owns subscriber records or delivery row creation (DG-13, handled by `21`, `23`).
- M1 evidence cites "provider sandbox success" but no provider exists (DG-12). `internal-files/delivery.md` repeats it.
- `docs/operations/DEPLOYMENT.md` proposes Prisma and npm commands; no ADR fixes the ORM or language (DG-15).
- Docs have no consent record, rights channel, CSRF or rate-limit rule; the standards add them (baseline wins, owner approves in `SPEC-LOCK.md`).
- Docs give no numeric performance or availability targets; standards defaults apply.
- Refund handling is named in SB-05 but no refund flow is in scope; `22` records nothing about refunds until SB-05 closes.

## 10. Items for the client's legal or compliance review
DPDP Act 2023 and DPDP Rules 2025 applicability and dates (the sources reviewed state 13 May 2027) · notice and consent wording · retention periods and erasure vs ledger and receipt retention (accountant) · breach-notification steps in `docs/operations/RUNBOOK.md` · tax treatment of receipts and the ₹29,500 price (SB-07) · processor terms with the hosting and storage providers · licence list in `docs/handover/DEPENDENCIES.md`. The price excludes legal, tax and security certification; nothing in this suite claims the product is compliant or secure.
