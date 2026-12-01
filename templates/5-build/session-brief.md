# Session Brief

<!--
The opening message for an agent build session. Fill it in and paste it.
For L3 (autonomous) runs, this plus the task card is the full instruction set.
-->

```markdown
You are implementing Task <T-n> for <feature>.

## Task
<paste the full agent task card, or link: docs/plans/<feature>/tasks/T-n.md>

## Read first
1. AGENTS.md (project conventions and rules)
2. <spec path + section>
3. <design path + section>
4. <reference implementation path>: follow its structure and style

## How to work
1. Explore the relevant code. Do not edit yet.
2. Propose a plan: files to change, approach, tests to add/run, risks.
   <L1/L2: Wait for my approval before editing.>
   <L3: Open a draft PR with the plan in its description, then proceed.>
3. Implement in small steps. Run the relevant tests after each step.
4. Run the acceptance checks from the task card and show me the actual output.
5. Run a self-review of your full diff against the task card and AGENTS.md rules.
   Report: scope deviations, test changes, new dependencies, open concerns.
6. <L3: Fill in the draft PR using .github/pull_request_template.md and mark it ready for review.>

## Stop and ask if
- The spec is ambiguous or conflicts with existing code
- You need to touch files outside the stated scope
- You need a new dependency
- A test seems wrong
- You've tried 3 approaches to the same failure
```

---

## Mid-session steering snippets

**Scope drift**
> Stop. You've changed `<file>`, which is out of scope for this task. Revert that
> change and note it in the PR as a follow-up suggestion.

**Test weakening**
> Don't modify that assertion. The test reflects the spec (AC-<n>). Fix the
> implementation, or explain specifically why the spec is wrong.

**Thrashing**
> Pause. Summarize what you've tried, what failed, and your current hypothesis.
> Don't edit anything until we agree on the next step.

**Context reset**
> Write a handoff note: what's done, what's left, key decisions, gotchas found.
> I'll start a fresh session with it.

**Repeat mistake → make it permanent**
> Add a rule to AGENTS.md under "Rules" or "Gotchas" so this doesn't recur.
> Keep it to one line with the reason.
