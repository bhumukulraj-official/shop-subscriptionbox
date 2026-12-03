# ADR-003 — Service-operator and subscriber authorization

- **Status:** Accepted
- **Context:** Operators manage plans/payments/schedules/exports, while subscribers may only see their own subscription and request skip/pause before cutoff.
- **Decision:** Use one maintained authentication mechanism with secure sessions and service-scoped authorization. Operators manage plans/service area/subscribers/payments/schedules/exports. Subscribers read own plan/subscription/credits and create own skip/pause requests under the cutoff. Worker may compute schedules/credits/exports but cannot approve payments, change plans or override cutoff. Every query checks service and subscriber ownership; anonymous access is denied except explicitly published plan fields.
- **Consequences:** No public subscriber data or cross-subscriber access is built. The client must own provisioning/offboarding. Multi-city or driver access needs a new ADR and price.
