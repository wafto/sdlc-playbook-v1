# AGENTS.md

<!--
Context file for AI coding agents. Keep it under ~300 lines.
- Claude Code: symlink CLAUDE.md -> AGENTS.md, or put "@AGENTS.md" in CLAUDE.md
- Put subsystem-specific guidance in nested AGENTS.md files
- Owner: <tech lead name>. Last reviewed: <YYYY-MM-DD>
Delete these comments and every section that doesn't apply.
-->

## Project overview
<!-- 3–5 sentences: what this is, who uses it, the main runtime pieces. -->
<Project> is a <type of system> that <does what> for <whom>.
Main components: <web app>, <API>, <worker>, <database>.

## Commands
| Task | Command |
|------|---------|
| Setup | `<make setup>` |
| Dev server | `<make dev>` |
| All tests | `<make test>` |
| Single test file | `<e.g. pnpm vitest run path/to/file.test.ts>` |
| Single test case | `<e.g. pytest path::test_name>` |
| Lint (autofix) | `<make lint-fix>` |
| Typecheck | `<make typecheck>` |
| Format | `<make fmt>` |
| DB migration (new) | `<command>` |

Before declaring a task done, run: `<lint && typecheck && relevant tests>`.

## Architecture map
<!-- Where things live. Agents waste the most time searching. -->
```
src/
  api/          HTTP handlers. Thin: validate → call service → map response
  services/     Business logic. All domain rules live here.
  repositories/ DB access only. No business logic.
  jobs/         Background workers
  lib/          Shared utilities. Check here before writing a helper.
```
Key flows: <e.g. "Order placement: api/orders → services/order → repositories/order + jobs/fulfillment">

Design docs: `docs/design/` · ADRs: `docs/adr/` · Specs: `docs/specs/`

## Conventions
<!-- Only what linters/formatters DON'T enforce. Be specific. -->
- Errors: <e.g. throw domain errors from services/errors.ts; handlers map them to HTTP codes>
- Validation: <e.g. zod schemas at API boundary only>
- Naming: <e.g. files kebab-case; React components PascalCase>
- Tests: <e.g. colocated *.test.ts; use factories in test/factories, never raw fixtures>
- Logging: <e.g. use lib/logger; structured fields; never log PII>
- Reference implementation to imitate: `<path/to/good/example>`

## Rules
<!-- Hard constraints. Phrase as MUST / NEVER. Each should have a reason. -->
- NEVER modify existing migrations; create a new one. (Already applied in prod.)
- NEVER add a dependency without it being listed in the task. (Supply chain review.)
- NEVER weaken or delete existing test assertions to make tests pass. Fix the code or explain in the PR.
- NEVER read or write `.env*`, `secrets/`, or credential files.
- MUST keep public API backward-compatible unless the task explicitly says otherwise.
- MUST add/update tests for every behavior change.
- <project-specific rule> — <reason>

## Gotchas
<!-- Things that have tripped agents/humans before. Add from retros. -->
- <e.g. "Dates are stored UTC but the reports module expects tenant-local; use lib/time.toTenant()">
- <e.g. "The `users` table is soft-deleted; always filter deleted_at IS NULL (or use UserRepo)">

## Workflow
- Work from the task card; stay within its scope. Note out-of-scope findings in the PR instead of fixing them.
- For non-trivial tasks, propose a plan before editing.
- Prefer small commits with Conventional Commit messages.
- If requirements are ambiguous, stop and ask rather than guess.

## Pointers
- Domain glossary: `docs/glossary.md`
- Subsystem context: `packages/<x>/AGENTS.md`
