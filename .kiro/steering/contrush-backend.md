---
inclusion: fileMatch
fileMatchPattern: ["src/**", "database/**", "tests/**", "Cargo.toml", "build.rs"]
---

# CONTRUSH backend steering (Rust, Laravel for Rust, PostgreSQL)

Load the matching Laravel skill from root `AGENTS.md` before writing code. Read the framework guide for every API you touch.

## Structure

- Organize by domain, matching the scaffold: handlers in `src/http/handlers/<resource>.rs`, models (with factory and policy in the same file) in `src/models/`, config in `src/config/`. No `utils`, `helpers`, `common`, repositories, or speculative abstraction layers.
- Admin handlers live under an `admin` module and routes under one admin route group with auth middleware. Public read handlers return published data only.
- Provider integrations (Mayar, R2, ZeptoMail, Groq) are small adapters in their own domain module so tests can fake them. Keep business rules (state transitions, entitlements, fallback, pricing) out of handlers.

## Data

- Localized entities use a base table plus a `<entity>_translations` table keyed by `(entity_id, locale)`; Indonesian (`id`) is the fallback (SRS §5.3).
- Explicit state columns with validated transitions (SRS §6). Payment status and fulfillment status are separate columns.
- Store money as integers in the provider's currency unit. Order items snapshot title, price, and type at checkout (SRS FR-035).
- Archiving or deleting a product never cascades to orders, payments, grants, or audit records.
- Timestamps in UTC. Add indexes for real access patterns and unique constraints for idempotency keys.

## Security-sensitive code (Tier A, see `docs/engineering/AGENT-WORKFLOWS.md`)

Admin auth, sessions, CSRF, authorization, migrations, payments and webhooks, entitlements and downloads, uploads, AI cost and rate limits, security headers. For these:

- Every protected action is checked on the server; test both the allowed and the denied path.
- Write deliberate-break evidence: temporarily remove the guard, show the test fails, restore it, and record this in the step report.
- Treat webhooks, return URLs, uploads, and model output as untrusted input. A redirect or query parameter never marks an order paid.
- Integration rules: `docs/AGENTS.md` §5.5 (R2), §5.6 (Mayar), §5.7 (ZeptoMail), §5.8 (Groq), §5.9 (baseline).

## Verified framework facts (laravel-rust 0.1.5)

- No SMTP transport ships with the framework; ZeptoMail needs a custom mail transport (see ADR-0005).
- The `s3` Cargo feature provides S3-compatible disks (works with R2 via `AWS_ENDPOINT`) and signed temporary URLs, max 7 days.
- Release builds produce one binary with migrations embedded; it reads `public/`, `resources/views/`, and `storage/` next to it.
- Tests: `refresh_database` gives each test a numbered copy of the `DATABASE_URL` database (e.g. `contrush_1`) inside a transaction that is never committed. Auto-increment IDs keep counting, so do not assert fixed IDs. The DB user needs CREATEDB.
- `.env.testing`, if present, replaces `.env` for tests.

## Tests

Follow the `testing-laravel-rust-apps` skill. HTTP feature tests with subsystem fakes for user-visible behavior; direct tests for jobs, listeners, state machines, and adapters. Never call real providers in automated tests. While iterating, run filtered tests (`cargo test <name>`); the full suite runs at the gate.
