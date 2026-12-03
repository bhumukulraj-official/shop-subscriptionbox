# Testing and acceptance — SubscriptionBox

Status: **cases defined; execution not yet recorded**. Use synthetic service area, plans, subscribers, payments and delivery dates. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| SB-F1-P / SB-F1-F | Service area/plans | **Pass:** the operator creates one service area and valid plans with frequency, price, delivery days and localities. | **Fail:** invalid price/frequency/locality or multiple-city configuration leaves the plan unchanged; subscriber/worker/anonymous cannot edit or read another operator's config. |
| SB-F2-P / SB-F2-F | Prepaid/manual payments | **Pass:** the operator records a valid payment/reference and the subscription paid period/credits/receipt are correct. | **Fail:** duplicate reference, invalid amount/period or stale subscription leaves the ledger unchanged; subscriber/worker/anonymous cannot record/alter or read others; no auto-debit occurs. |
| SB-F3-P / SB-F3-F | Cutoff skip/pause | **Pass:** a subscriber skips before cutoff or pauses/resumes under SB-02/SB-03 and the schedule/credit effect is correct. | **Fail:** after-cutoff, expired subscription or stale version leaves the schedule unchanged; subscriber cannot skip another or override cutoff; worker cannot change plans/payments; overrides require operator reason/audit. |
| SB-F4-P / SB-F4-F | Locality delivery export | **Pass:** the selected date exports only active scheduled deliveries grouped by locality with approved fields and export ID. | **Fail:** no deliveries is a true empty state; skipped/paused/expired records are excluded; export failure is retryable and leaves deliveries unchanged; subscriber/worker/anonymous cannot export; formula cells are escaped. |

## Cutoff, credit and schedule checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including pause/resume/expiry, delivered marking and operator override.
- Test cutoff boundaries in the approved time zone, daylight/time edge cases if applicable, skip credits, pause carry-forward and expiry.
- Re-run schedule generation and exports for the same subscription/date/version and confirm no duplicate deliveries/batches.
- Verify export grouping/order/fields and that skipped/paused/expired records are excluded with the approved summary.

## Security and operational checks

- Subscriber sees only own plan/subscription/credits/deliveries; operator-only payment/schedule/export functions are enforced server-side.
- Payment references, addresses and subscriber data are absent from logs/public pages; retention and formula escaping are verified.
- Staging smoke, backup restore and one representative plan/payment/skip/pause/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-subscriber access, cutoff/credit-integrity or data-loss defect is accepted. The service operator/accountant approves F1–F4, plan/cutoff/pause/export/receipt rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Payment/schedule evidence | Plan/payment reference, paid period/credits and skip/pause/cutoff result |
| Export evidence | Export ID, date/locality grouping, included/excluded counts and retry |
| Handover | Accepted limitations, retention owner and client signatory |
