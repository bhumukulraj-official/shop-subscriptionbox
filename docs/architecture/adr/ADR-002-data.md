# ADR-002 — PostgreSQL with versioned schedules and manual receipts

- **Status:** Accepted
- **Context:** Paid periods, skips/pauses/credits and delivery exports must be consistent and reproducible. Manual payment references can be entered twice.
- **Decision:** Use PostgreSQL for `ServiceArea`, `Plan`, `Subscriber`, `Subscription`, `Receipt`, `Delivery`, `SkipPauseEvent`, `CreditLedger`, `ExportBatch` and `AuditEntry`. Enforce unique operator + payment reference, unique subscription + delivery date and unique export IDs. Store schedule/cutoff/rule versions and append-only credit/skip/pause history.
- **Consequences:** Delivery and credit evidence is auditable and retries do not duplicate schedules/exports. The client must approve retention and cutoff/credit rules. Exact constraints/indexes are set after SB-01 to SB-06 close.
