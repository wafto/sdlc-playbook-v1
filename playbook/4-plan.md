# Phase 4 — Plan

**Goal:** Break the design into **agent-sized, independently verifiable tasks**,
each with a risk tier, autonomy level, and clear done criteria.

Task decomposition is the core skill of AI-native engineering. Good tasks let
agents succeed on the first or second attempt. Bad tasks produce sprawling
diffs that nobody can review.

## What makes a good agent task

| Property | Guideline |
|----------|-----------|
| **Single concern** | One behavior or one refactor. Not "add feature and clean up module." |
| **Verifiable** | Has acceptance checks that a machine can run (tests, type checks, a curl command) |
| **Bounded** | Target diff under ~400 changed lines (excluding generated code and snapshots). Over that, split it. |
| **Context-complete** | The task card links everything needed: spec section, design section, relevant files, ADRs, examples to follow |
| **Independent** | Can merge on its own without breaking main, behind a flag if needed |
| **Tiered** | Has a risk tier and autonomy level |

## Decomposition patterns

- **Contracts → implementation → integration.** Types and schemas first, then
  parallel implementation against them, then wiring.
- **Walking skeleton first.** An end-to-end thin slice behind a flag, then
  thicken. This catches integration issues while they're cheap.
- **Tests-first tasks.** For T2+, a separate task writes the failing tests
  from acceptance criteria, reviewed by a human, *before* the implementation
  task. This stops the agent from writing tests that just confirm its own
  implementation.
- **Refactor separately.** Preparatory refactors go in their own PR ("make the
  change easy, then make the easy change").

## Entry gate
- Approved spec (+ design, if required), or a clearly scoped issue for patch-size
  work (see [Right-sizing](principles.md#right-sizing-the-process))

## Exit gate
- [ ] Every spec acceptance criterion maps to at least one task
- [ ] Each task has a tier, autonomy level, verification steps, and links to context
- [ ] Dependencies and parallelizable work are identified
- [ ] T3+ tasks have named reviewers assigned up front

## Steps

| Step | Human | AI |
|------|-------|----|
| 1. Draft breakdown | — | Decomposes the spec + design into tasks using the template; flags tasks over the size limit |
| 2. Review breakdown | Tech lead checks sequencing, sizing, missing work (migrations, docs, flags, cleanup) | Coverage check: maps acceptance criteria → tasks, reports gaps |
| 3. Tier and assign | **Sets risk tier and autonomy**, assigns operators | Suggests tiers based on the rubric and touched paths |
| 4. Write task cards | Reviews T2+ cards | Generates task cards from the breakdown |

## Parallelism
Agents make parallel work cheap; integration is the hard part. Parallelize
only tasks that touch disjoint files or depend solely on committed contracts.
Use separate branches or worktrees per agent. Sequence anything touching the
same module.

## Anti-patterns
- Task = "implement the spec." That's a project, not a task.
- Estimating in agent-minutes. Estimate the human time: specifying, reviewing,
  integrating. That's the real constraint.
- Forgetting the non-code tasks: feature flag setup, dashboards, runbook,
  docs, removing the flag later.

## Templates
- [Task breakdown](../templates/4-plan/task-breakdown.md)
- [Agent task card](../templates/4-plan/agent-task-card.md)
