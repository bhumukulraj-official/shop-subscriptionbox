# Handover — SubscriptionBox

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹29,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for plans/paid periods, manual payments, skip/pause and delivery export |
| Live/staging application | Not deployed | HTTPS URL, operator/subscriber access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private delivery/receipt export | Not configured | Export sample, locality grouping, access policy and retention |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no payment gateway/auto-debit/route provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named service operator/accountant signatory and approval date |

## Product-specific artifacts to verify

- One service area's plans with frequency/pricing/delivery days and paid-period activation.
- Prepaid/manual/UPI payment references with uniqueness, receipt format and duplicate/refund handling.
- Cutoff time/time zone, skip/credit rules and operator override; pause/resume/expiry/schedule regeneration/credit carry-forward.
- Delivery status/delivered marking and locality-grouped export with approved fields/retention.
- Permission evidence: subscriber/worker cannot access other subscribers, alter plans/credits or export; no auto-debit/route/driver claim.

## Open integration/compliance gates

- SB-01: plan frequency, pricing, delivery days and paid-period activation — Client service operator — **Open — blocker**.
- SB-02: cutoff time/time zone, skip/credit rules and operator override — Client service operator — **Open — blocker**.
- SB-03: pause/resume/expiry, schedule regeneration and credit carry-forward — Client service operator — **Open — blocker**.
- SB-04: delivery status/delivered marking, export fields/grouping and retention — Client service operator — **Open — blocker**.
- SB-05: manual/UPI reference uniqueness, receipt format and duplicate/refund handling — Client service operator + accountant — **Open — blocker**.
- SB-06: locality/service-area limits, subscriber access, representative fixtures and acceptance signatory — Client owner — **Open — blocker**.
- SB-07: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, plan/cutoff/credit/payment/export rule versions, synthetic fixtures, receipt/delivery samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies plans, payments, skip/pause, delivery export and restore. Confirm plan/subscription/payment/credit/delivery/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, plan/cutoff/credit/payment/export versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed SubscriptionBox one-service-area manual-prepaid pilot**. Do not call it built, auto-debit-enabled or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed subscriber/address/payment data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm plan/cutoff/credit/pause/payment/delivery/export/service-area rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
