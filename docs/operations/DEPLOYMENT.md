# Deployment, integrations and operations — SubscriptionBox

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, private delivery-export storage or production URL exists yet. Runtime: one Next.js full-stack application with server-side subscription/scheduling/export modules and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private delivery-export/receipt storage.
- Client service operator/accountant supplies plan frequency/pricing/delivery days/paid-period activation (SB-01), cutoff time/time zone/skip/credit/operator override (SB-02), pause/resume/expiry/schedule regeneration/credit carry-forward (SB-03), delivery status/delivered marking/export fields/grouping/retention (SB-04), manual/UPI reference uniqueness/receipt format/duplicate/refund handling (SB-05), locality/service-area limits/subscriber access, representative fixtures and acceptance signatory.
- No payment gateway, auto-debit, route optimizer, driver app or multi-city account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live payment or delivery provider. Before activation, verify plan/paid-period activation, manual/UPI receipt uniqueness, cutoff skip/credit, pause/resume/expiry/regeneration and locality-grouped delivery export with synthetic subscribers. Confirm no auto-debit, route optimization or driver tracking is claimed. Any future payment/route/driver integration needs a new ADR, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production service areas, databases and export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator/subscriber sessions.
- `PLAN_FREQUENCY_RULES`, `PLAN_PRICING`, `DELIVERY_DAYS`, `PAID_PERIOD_ACTIVATION_RULE` — plan/subscription behavior.
- `CUTOFF_TIME`, `CUTOFF_TIME_ZONE`, `SKIP_CREDIT_RULE`, `OPERATOR_OVERRIDE_RULE` — cutoff/skip behavior.
- `PAUSE_RESUME_RULE`, `SUBSCRIPTION_EXPIRY_RULE`, `SCHEDULE_REGENERATION_RULE`, `CREDIT_CARRY_FORWARD_RULE` — schedule/credit behavior.
- `DELIVERY_STATUSES`, `DELIVERED_MARKING_RULE`, `DELIVERY_EXPORT_FIELDS`, `LOCALITY_GROUPING_RULE`, `DELIVERY_RETENTION_DAYS` — delivery/export.
- `MANUAL_UPI_REFERENCE_RULE`, `RECEIPT_FORMAT`, `DUPLICATE_REFUND_RULE`, `SERVICE_AREA_LIMITS`, `SUBSCRIBER_ACCESS_RULE` — payment/access controls.
- `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private export, retention and sanitized logging.

Never commit subscriber addresses/contact/payment data, delivery exports, credentials or session secrets. Use synthetic subscribers until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private delivery/receipt storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: invalid plan/paid period, duplicate/refunded payment, cutoff skip/credit, pause/resume/expiry and unauthorized/failed delivery export.
4. Verify plan/pricing/delivery days, manual/UPI receipt uniqueness, cutoff/skip/credit, pause/resume/regeneration and locality-grouped export/delivered marking. Confirm no auto-debit/route/driver call and subscriber cannot access another subscriber's plan/deliveries.
5. Deploy production only after client approval. Record version, migration, plan/cutoff/credit/export versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client service operator/technical contact owns database/export backups and subscriber/payment/delivery retention. Proposed baseline until SB-06 closes: daily encrypted PostgreSQL and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Plan/subscription/payment/credit/delivery/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe paid-period/activation errors, cutoff/skip/credit anomalies, schedule regeneration failures, delivery export failures, database health and backup age. Alert through one client-approved channel without subscriber/address/payment payloads or secrets. No external payment/delivery provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect schedule/credit/delivery:** pause schedule regeneration/export, preserve plan/cutoff/credit evidence, obtain operator correction and identify affected subscribers before resuming.
- **Duplicate/incorrect payment/receipt:** pause receipt/activation, preserve reference/receipt evidence, obtain accountant correction and reconcile paid periods before reissuing.
- **Subscriber/address/payment exposure:** revoke affected sessions/exports, stop public sharing, preserve sanitized evidence and notify the service operator under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
