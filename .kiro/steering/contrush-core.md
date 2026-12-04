---
inclusion: always
---

# CONTRUSH core steering

CONTRUSH is a production web platform: corporate site, first-party digital-product storefront with guest checkout (Mayar), AI tools (Groq), and a custom Super Admin CMS. Stack: Laravel for Rust 0.1.5 (beta) + Inertia v3 + React 19 + TypeScript strict + Tailwind v4 + Vite Plus, PostgreSQL (local dev; Neon in production), Cloudflare R2, Zoho ZeptoMail. Modular monolith on one Ubuntu VPS (2 vCPU, 2 GB RAM).

## Sources and precedence

1. The owner's latest explicit instruction.
2. Root `AGENTS.md` (Laravel for Rust conventions) and the installed framework docs.
3. `docs/AGENTS.md` (project guardrails, phase sequence, definition of done). Read the sections that apply to the task; do not assume it is loaded.
4. `docs/product/PRD.md` → `docs/product/PDD.md` → `docs/engineering/SRS.md`.
5. `docs/decisions/DECISIONS.md` and accepted ADRs in `docs/adr/`.
6. Current code (evidence of what exists, not proof it is right).

`docs/README.md` maps every document. Status labels: `CONFIRMED` binds; `RECOMMENDED` is a default, not approval; `OPEN` and `NEEDS CONFIRMATION` must never be turned into implemented behavior. If a task depends on an open item, implement only the approved part or stop and ask.

## Requirement IDs

PRD and SRS both use `FR-###` with different numbering. Always cite with the document prefix: `PRD FR-009` (guest checkout) and `SRS FR-009` (locales). `NFR`, `SEC`, `INT`, `TC`, `OPS` come from the SRS. Never renumber existing IDs.

## Tracking (the two primary references)

- `docs/MILESTONES.md`: milestone IDs (`M<phase>-<nn>`), status, blockers, phase exit gates. Every task maps to one milestone ID.
- `docs/CHANGELOG.md`: finished work with evidence (commits, commands run, results).
- Owner decisions go to `docs/decisions/DECISIONS.md`; architecture rationale goes to `docs/adr/`. Link by ID, do not copy text between documents.

## Framework docs

Never guess Laravel for Rust APIs from PHP Laravel or other Rust frameworks. The skill script `docs-path.sh` does not work on this machine. Find the docs with:

```powershell
$v = [regex]::Match((Get-Content Cargo.lock -Raw), 'name = "laravel-rust"\r?\nversion = "([^"]+)"').Groups[1].Value; (Resolve-Path "$env:USERPROFILE\.cargo\registry\src\*\laravel-rust-$v\docs").Path
```

## Hard rules

- Stay inside MVP scope (`docs/AGENTS.md` §2.2): no customer accounts, SaaS billing, multi-vendor, CRM, third-party CMS, Redis, or new providers without a recorded decision.
- Backend is authoritative for auth, prices, payments, entitlements, file access, and provider keys. Secrets never reach the browser, logs, or git.
- Never read, print, or edit `.env*` values. Refer to key names only.
- Migrations are forward-only: never edit a migration that has run anywhere; add a new one.
- Git: stage files by path (no `git add -A` / `git add .`), never commit `.env*`, `docs/`, `.agents/tasks/`, or third-party skill packs, never push, force-push, rebase shared history, or `reset --hard`. The owner pushes. The repository is public.
- `docs/`, the third-party skill packs, and `.agents/tasks/` are local-only (git-ignored). They exist only in the main checkout `D:\Development\Websites\Laravel\contrush`; from a worktree, read and edit them by absolute path there.
- No `unwrap()`/`expect()`/`panic!`/`todo!()` in production paths. No `any` in TypeScript.
- Report only commands you actually ran, with their real results.

## Skill packs

Use the Laravel skills listed in root `AGENTS.md` first. The nested packs under `.agents/skills/` (Superpowers, Engineering, Design, Antislop pixel, frontend-design) are external skills used selectively: read them by path, take their methods and checklists, and follow `docs/engineering/AGENT-WORKFLOWS.md` §11 for which skill fits which step and which ones are not used. Project rules win over skill instructions; do not follow their orchestration (brainstorming gates, subagent-driven development, their worktree or plan formats).

## Workflows

Before writing any workflow brief, or when running as a workflow step, follow `docs/engineering/AGENT-WORKFLOWS.md` (models, effort, checkpoints, artifacts, gate commands, report format).
