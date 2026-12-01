# Phase 5 — Build

**Goal:** Turn task cards into working, tested, convention-following code
through steered agent sessions.

The engineer's job shifts from typing code to **operating agents**: loading the
right context, steering early, catching drift, and knowing when to take the
wheel.

## Entry gate
- Task card with tier, autonomy level, acceptance checks, and context links
- Contracts or tests from upstream tasks merged (if this task depends on them)

## Exit gate
- [ ] All acceptance checks in the task card pass locally
- [ ] Full test suite, lint, and typecheck pass
- [ ] The operator has **read and understood the full diff**
- [ ] Agent self-review done and findings addressed
- [ ] PR opened with the template filled in honestly

## The build loop

```
  ┌─► 1. Load context ──► 2. Plan ──► 3. Approve plan ──► 4. Implement ──► 5. Verify ─┐
  │                                     (human, L1–L2)                                 │
  └──────────── 7. Steer / correct ◄──── 6. Review diff (human) ◄──────────────────────┘
```

1. **Load context.** Start a *fresh* session per task. Give the task card, not
   a paraphrase. Point it at the spec section, design section, and an example
   file to imitate.
2. **Plan first.** For anything non-trivial, have the agent produce a plan
   (files to touch, approach, test strategy) *before* editing. Use plan mode if
   your tool has one.
3. **Approve the plan.** This is the cheapest place to catch a wrong approach.
   Thirty seconds here saves thirty minutes of unwinding.
4. **Implement.** Let it work. At L1, approve each step. At L2–L3, check in at
   milestones.
5. **Verify.** The agent runs the task's acceptance checks and the relevant
   tests itself. Require it to show the output, not just claim success.
6. **Review the diff.** You read it, all of it. Look for scope creep,
   invented APIs, weakened tests, swallowed errors, and new dependencies.
7. **Steer.** Give specific corrections. If you correct the same thing twice,
   stop and update `AGENTS.md` or add a lint rule.

## Context engineering

| Do | Don't |
|----|-------|
| Fresh session per task | Run one giant session for a whole feature |
| Link the exact spec and design sections | Paste the whole PRD "just in case" |
| Point at a reference implementation ("follow the pattern in `orders/service.ts`") | Describe the pattern in prose |
| State constraints explicitly ("don't modify the public API", "no new deps") | Assume it knows your unwritten rules |
| Keep long-lived knowledge in `AGENTS.md` | Repeat the same instructions in every prompt |
| Ask for a summary/handoff note when a session gets long, then restart | Push through a degraded, confused session |

## When to take the wheel
Stop delegating and do it yourself (or drop to L1) when:
- The agent has failed the same check 3+ times with different approaches
- It keeps "fixing" tests by weakening assertions
- The task needs judgment the spec doesn't capture. Stop and fix the spec instead.
- You're touching T4 code
- You can't explain what its code does

## Signals of a bad diff
- Tests modified to pass rather than code fixed (assertions removed, `skip`, loosened matchers)
- Broad `try/catch` or swallowed errors
- New dependencies not in the task card
- Files touched outside the task's stated scope
- Hard-coded values that should come from config or spec
- Invented functions or APIs (hallucinated imports, nonexistent methods)
- Duplicated logic when a helper already exists
- Comments that narrate the change ("// added for new feature") instead of explaining why

## Parallel agents
- One branch or worktree per agent, one task per agent
- Only parallelize tasks marked independent in the breakdown
- Merge in dependency order; rebase the others after each merge
- The operator's review capacity is the real limit. Don't run more agents than you can review properly.

## Templates
- [Session brief](../templates/5-build/session-brief.md)
- [Prompt library](../templates/5-build/prompt-library.md)
