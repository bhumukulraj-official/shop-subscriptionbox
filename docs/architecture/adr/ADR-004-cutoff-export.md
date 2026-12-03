# ADR-004 — Deterministic cutoff/credit scheduling and idempotent delivery export

- **Status:** Accepted
- **Context:** Skip/pause requests depend on time zone and cutoff, credits can be misapplied, and daily exports can be regenerated or partially fail.
- **Decision:** Evaluate cutoff and schedule in the approved time zone using versioned rules. Persist skip/pause and credit effects as append-only events; operator overrides require a reason. Generate deliveries idempotently per subscription/date/rule version. Export only active scheduled deliveries for the selected date/service area, grouped by locality, with an export ID and formula escaping. Mark an export complete only after the full file is validated.
- **Consequences:** Cutoff and delivery outcomes are explainable and reproducible. The client must close cutoff/credit/pause/export rules. Auto-debit, route optimization or driver tracking requires new scope and provider review.
