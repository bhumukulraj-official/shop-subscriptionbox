# Progress ledger · SubscriptionBox

Build agents update this file at the end of each prompt. Allowed prompt statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED (<decision ID>)`. Allowed case statuses: `NOT RUN`, `UNIT PASS`, `INTEGRATION PASS`, `E2E PASS`, `FAIL`. A case is `PASS` only with a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Status | Notes / commit |
|---|---|---|
| `10-discovery-spec-lock` | NOT STARTED | |
| `11-plan` | NOT STARTED | |
| `12-scaffold` | NOT STARTED | |
| `13-ci-guardrails` | NOT STARTED | |
| `14-data-model` | NOT STARTED | |
| `15-auth-permissions` | NOT STARTED | |
| `16-cross-cutting-foundations` | NOT STARTED | |
| `20-feature-F1-service-area-plans` | NOT STARTED | |
| `21-support-subscribers` | NOT STARTED | |
| `22-feature-F2-prepaid-payments` | NOT STARTED | |
| `23-support-delivery-schedule` | NOT STARTED | |
| `24-feature-F3-cutoff-skip-pause` | NOT STARTED | |
| `25-feature-F4-locality-export` | NOT STARTED | |
| `33-files-and-storage` | NOT STARTED | |
| `35-background-work` | NOT STARTED | |
| `38-ui-states-and-a11y` | NOT STARTED | |
| `39-privacy-consent-retention` | NOT STARTED | |
| `50-unit-test-gap-pass` | NOT STARTED | |
| `51-integration-tests` | NOT STARTED | |
| `52-e2e-acceptance` | NOT STARTED | |
| `53-negative-security-privacy-tests` | NOT STARTED | |
| `54-concurrency-idempotency-resilience` | NOT STARTED | |
| `55-test-evidence-register` | NOT STARTED | |
| `56-accessibility-and-responsive-checks` | NOT STARTED | |
| `57-performance-smoke` | NOT STARTED | |
| `60-self-review-and-human-pass` | NOT STARTED | |
| `61-security-review` | NOT STARTED | |
| `62-independent-review` | NOT STARTED | |
| `63-supply-chain-and-license-audit` | NOT STARTED | |
| `70-deployment-staging` | NOT STARTED | |
| `71-backup-restore-runbook` | NOT STARTED | |
| `72-handover-docs` | NOT STARTED | |
| `73-release-gate-audit` | NOT STARTED | |
| `90-bugfix` | NOT STARTED | utility, run on demand |
| `91-change-request` | NOT STARTED | utility, run on demand |
| `92-resume-context` | NOT STARTED | utility, run on demand |
| `93-dependency-update` | NOT STARTED | utility, run on demand |

Skipped by design (see `00-PLAYBOOK.md §8`): `30`, `32`, `34`, `36`.

## Acceptance cases

Doc IDs are from `docs/engineering/TESTING_STRATEGY.md`. `SB-X1..SB-X7` are derived IDs for its "Cutoff, credit and schedule checks" and "Security and operational checks".

| Case | Meaning | Owning prompt(s) | Level(s) | Status |
|---|---|---|---|---|
| SB-F1-P | operator creates one service area and valid plans | `20` | unit, integration, e2e (`52` J1) | NOT RUN |
| SB-F1-F | invalid plan/second city leaves plan unchanged; roles denied | `20`, `15` | unit, integration | NOT RUN |
| SB-F2-P | valid payment gives correct paid period, credits, receipt | `22` | unit, integration, e2e (`52` J1) | NOT RUN |
| SB-F2-F | duplicate reference, bad amount, stale subscription; roles denied; no auto-debit | `22`, `14` | unit, integration, e2e (`52` J3) | NOT RUN |
| SB-F3-P | skip before cutoff, pause/resume, credit effect | `24` | unit, integration, e2e (`52` J1) | NOT RUN |
| SB-F3-F | after cutoff, expired, stale version; override needs reason and audit | `24` | unit, integration, e2e (`52` J2) | NOT RUN |
| SB-F4-P | export only active scheduled deliveries grouped by locality | `25` | unit, integration, e2e (`52` J1) | NOT RUN |
| SB-F4-F | true empty; exclusions; retryable failure; roles denied; formula escape | `25`, `33` | unit, integration, e2e (`52` J4) | NOT RUN |
| SB-X1 | every legal and illegal subscription/delivery transition | `23`, `24`, `35` | unit | NOT RUN |
| SB-X2 | cutoff boundaries, skip credits, pause carry-forward, expiry | `24`, `35` | unit, integration | NOT RUN |
| SB-X3 | schedule and export re-run is idempotent, no duplicates | `16`, `23`, `25`, `35` | unit, integration | NOT RUN |
| SB-X4 | export grouping, order, fields, excluded counts | `25` | unit, integration | NOT RUN |
| SB-X5 | subscriber sees own data only; operator-only functions server-side | `15`, `21`, `23`, `53` | integration, e2e (`52` J3) | NOT RUN |
| SB-X6 | no payment refs/addresses in logs or public pages; retention; formula escape | `16`, `33`, `39`, `53` | unit, integration | NOT RUN |
| SB-X7 | staging smoke, restore drill, representative verification | `70`, `71`, `55` | staging smoke | NOT RUN |

## Decisions and deviations

(empty — record each approved assumption, closed decision, ADR and deviation here with date, ID and approver)
