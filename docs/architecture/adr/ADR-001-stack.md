# ADR-001 — Next.js full-stack application without payments/routing providers

- **Status:** Accepted
- **Context:** SubscriptionBox needs one operator UI and a restricted subscriber view for plans, manual payments, skips/pauses and delivery exports. Auto-debit and route optimization are excluded.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules for plans, subscriptions, schedules, credits and exports. Compute cutoff/schedule projections in the approved time zone. Do not add a payment gateway, auto-debit, driver app or route optimizer.
- **Consequences:** One deployment fits ₹29,500. The client must approve hosting and manual payment/receipt workflows. Auto-debit, multiple cities or route optimization requires a new ADR and scope/price review.
