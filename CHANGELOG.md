## 2026-12-14 — Bilingual documentation and feature previews

- Added matching Indonesian/English README files with language links and the owner logo.
- Added three browser captures of actual feature screens with route, revision and SHA-256 evidence.
- Updated verification notes; production integrations and prior QA/legal status remain unverified.

# Changelog

## Unreleased - 2026-12-13

- Add a local UI preview, a manifest-based stack diagram, asset sources, and verification evidence to the commercial README.
- Keep deployment, ZIP packaging, remote push, and final commercial terms pending.

All notable changes to **Velora Mng-Task** will be documented in this file.

## [1.0.0] - 2026-12-13

### Security Hardening
- Removed hardcoded live credentials and connection strings from `wrangler.jsonc` `vars` (secrets must be configured via `wrangler secret put` or Cloudflare Dashboard).
- Updated `.env.example` to match the actual PostgreSQL/Neon and session environment variables without secrets.
- Restricted `/api/neon-status` endpoint to authenticated `OWNER` users only (previously unauthenticated).
- Updated `mngtask_impersonate` cookie in `/api/impersonate` to use `secure: !dev` in production.
- Added `escapeLike` sanitization to `listUsers` search query in `src/lib/server/queries/users.ts`.
- Added task access validation (`getTaskForUser`) when linking `taskId` in `/reminders` create/update actions, plus status validation in `bulkToggle`.
- Added strict `ReportType` and `YYYY-MM-DD` `referenceDate` validation in `/reports` generate action.

### Documentation & Licensing
- Added `COMMERCIAL-LICENSE.md`, `THIRD-PARTY-NOTICES.md`, `VERSION` (`1.0.0`), and `CHANGELOG.md`.
- Updated `README.md` with Velora ID commercial branding, accurate environment/Cloudflare secret instructions, and licensing references.
