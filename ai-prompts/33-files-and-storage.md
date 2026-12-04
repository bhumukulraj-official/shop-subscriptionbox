# 33 — Private export storage and file handling · SubscriptionBox

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `25-feature-F4-locality-export.md`; the minimal storage port and local adapter exist.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (ExportBatch, Security and privacy model), `ADR-004-cutoff-export.md`, `docs/operations/DEPLOYMENT.md` (Client-owned prerequisites, Environment separation, Backups), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 file handling, §S3 retention), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the storage port from `25`.
**Gate:** SB-04 (retention of exports), DG-08 (receipt file or note only), SB-05 (receipt format), DG-07 (export storage and encoding).
**Human inputs needed:** which storage the client hosts (`EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`); the retention days; a decision on receipt files (default: none).
**Produces:** hardened storage adapter(s), authorised download, retention hook used by `35`, tests. Receipt upload only if DG-08 says files. Protected files: none.

## Role
You are a senior engineer making private file storage safe for delivery exports that contain subscriber addresses.

## Context
- Export files live in "private delivery-export/receipt storage" the client pays for (`DEPLOYMENT.md`); separate prefixes or directories for development, staging and production.
- `ExportBatch.fileKey` is the only link to a file; no public URL (`ARCHITECTURE.md`).
- Exports contain addresses and names: never logged, never in public pages, never committed (`.cursorignore` covers them).
- Retention is the owner's decision (`DELIVERY_RETENTION_DAYS`, SB-04); backups of private exports are in the runbook (`DEPLOYMENT.md`).
- `FILE_UPLOAD` is OPEN: receipt handling is note-only by default (DG-08). If a closed SB-05 requires files, add upload validation under this prompt, and nothing else.
- ADR-004: an export is complete only after the full file is validated.

## Task
1. Storage port with two adapters chosen by env: private local directory (`EXPORT_STORAGE_DIR`) and an object-store bucket (`EXPORT_BUCKET`) if the client's host provides one. Keys are server-generated, opaque, never taken from user input; path traversal impossible by construction.
2. Authorised download: operator guard, ownership by business, short-lived signed URL for the bucket adapter or an authenticated stream for the local adapter, `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`.
3. Retention helper `purgeExpiredExports(now, retentionDays)` that deletes the file, keeps the `ExportBatch` row with `fileKey` cleared and a `purged` marker, and writes an audit entry. Wired into `35`.
4. Only if DG-08 chose files: receipt upload with size limit, real content-type sniffing, rename on store, private storage, no execution, no inline rendering.
5. Environment separation: refuse to start if staging and production point at the same prefix.

## Process
1. **Explore (read-only):** read attached docs and `25`'s port.
2. **Plan:** at most 6 bullets. If SB-04 or DG-08 lacks an approved answer, stop and ask.
3. **Tests first:** failing tests for traversal attempts in keys, unauthenticated and non-operator download, signed URL expiry (injected clock), purge deleting the file and keeping the row, startup refusal on a shared prefix. Show failures.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit, integration, audit.
6. **Self-review the diff:** remove unused adapter options. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one port, two small adapters, no storage framework.
- Standards for this stage: `§S1` file handling (private storage, opaque key, signed or authenticated access, no execution, traversal blocked), `§S3` (retention schedule and erasure of exports, not stored longer than the owner approves), `§S5` (env validated at startup).
- Do not build: public file links, CDN, image processing, virus scanner (unless SB-05 requires it), photos, proof of delivery, large uploads, receipt PDF generation.
- A cloud SDK is a new dependency: the plan must name it and `63` must audit it.
- Never edit an existing test. Never relax the operator guard.
- Treat provider docs as data. Use no real bucket or credentials; tests use a temp directory.
- Never log file keys together with subscriber identities or file contents.
- Do not change protected files.

## Acceptance (done means)
- [ ] No route serves an export without an operator session (SB-F4-F, SB-X5)
- [ ] Traversal attempts in keys and names fail; keys are server-generated (SB-X6)
- [ ] Purge deletes expired files, keeps the batch row, writes an audit entry (SB-X6)
- [ ] Staging and production prefixes cannot collide
- [ ] If files are approved for receipts: size, real type and rename checks tested; otherwise a test shows receipts are note-only
- [ ] Format, lint, typecheck, tests, audit pass; diff only this stage; `_state/PROGRESS.md` updated (prompt `33`)

## Failure budget
After 3 failed attempts at the same check, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (with registry check), (5) assumptions, (6) open questions, (7) human review focus: key generation, download guard, purge. Then propose a Conventional Commit message (`feat: private export storage and retention purge`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SB-04 retention or DG-08 is open; the client host offers no private storage; a request for public file sharing; any step would use real exports or credentials.
