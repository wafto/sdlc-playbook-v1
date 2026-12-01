# Phase 0 — Foundation (one-time setup, then maintained)

Before running features through the cycle, set up the ground the agents stand
on. Teams that skip this get inconsistent output and blame the model.

## Outcomes

- Agents can build, test, and lint the project with **one documented command each**.
- Agents have a **context file** that tells them how the codebase works and what to avoid.
- The team has an agreed **AI usage policy**, **risk tiers**, and **Definition of Done**.
- **Guardrails** are enforced by tooling: sandbox, permissions, secrets, CI.

## Checklist

### 1. Make the repo agent-operable
- [ ] Single-command setup (`make setup` / `./bin/setup`), idempotent
- [ ] Fast single-command checks: `test`, `lint`, `typecheck`, `format`
- [ ] The ability to run a *single* test file or test case (agents iterate on these)
- [ ] Deterministic tests. Flaky tests poison agent loops: the agent "fixes" things that weren't broken.
- [ ] Seed data and fixtures for local runs
- [ ] CI runs the same commands as local

### 2. Write the context file
- [ ] Copy [AGENTS.md template](../templates/0-foundation/AGENTS.md) to the repo root
- [ ] For Claude Code: `ln -s AGENTS.md CLAUDE.md` (or have CLAUDE.md import it)
- [ ] Keep it under roughly 300 lines. Link to deeper docs instead of inlining them.
- [ ] Nested context files for distinct subsystems (`packages/billing/AGENTS.md`)
- [ ] Owner assigned (usually the tech lead). Reviewed monthly.

**What belongs in context:** commands, architecture map, conventions that
linters can't enforce, known gotchas, "never do X" rules, where things live.
**What doesn't:** things a linter enforces, long tutorials, anything that goes
stale weekly.

### 3. Encode standards in tooling
- [ ] Formatter + linter with autofix, run in pre-commit and CI
- [ ] Type checking at the strictest level the codebase can sustain
- [ ] Architecture rules as tests or lint rules where possible (import boundaries, forbidden APIs)
- [ ] Agent hooks (for example Claude Code hooks) to run formatters after edits and block dangerous commands

### 4. Guardrails
- [ ] Agents run in a sandbox or container with no production credentials
- [ ] Secrets are never in context files, prompts, or repo; secret scanning in CI
- [ ] Least-privilege permissions for agents (allowlist commands; no `git push --force`, no prod DB)
- [ ] Branch protection: no direct pushes to main; required reviews by tier
- [ ] CODEOWNERS for T3/T4 areas
- [ ] Dependency policy: agents can't add dependencies without explicit approval (check in review)

### 5. Agree on policy
- [ ] [AI usage policy](../templates/0-foundation/ai-usage-policy.md): approved tools and models, data rules, disclosure
- [ ] [Risk tiers](../templates/0-foundation/risk-tiers.md) mapped to *your* codebase's directories and domains
- [ ] [Definition of Done](../templates/0-foundation/definition-of-done.md)
- [ ] PR template installed: copy [pr-template](../templates/6-verify/pull-request-template.md) to `.github/pull_request_template.md`

### 6. Reusable commands (optional but high-leverage)
Turn repeated prompts into versioned slash commands or skills in the repo, for
example `/spec`, `/plan-tasks`, `/implement-task`, `/self-review`, `/release-notes`.
Use the [prompt library](../templates/5-build/prompt-library.md) as a starting point.

## Exit gate
An engineer new to the repo can start an agent session with a task card and get
a passing, convention-following PR **without verbal explanation**. Test this
with a real task before declaring foundation done.

## Templates
- [AGENTS.md](../templates/0-foundation/AGENTS.md)
- [AI usage policy](../templates/0-foundation/ai-usage-policy.md)
- [Risk tiers rubric](../templates/0-foundation/risk-tiers.md)
- [Definition of Done](../templates/0-foundation/definition-of-done.md)
