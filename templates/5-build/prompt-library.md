# Prompt Library

Reusable prompts for each phase. Version them here; turn the most-used ones into
slash commands or skills in your repo (for example `.claude/commands/<name>.md`).

Placeholders: `<like-this>`.

---

## Discover

### Problem red-team
```
Here is a problem brief: <path>.
Argue as strongly as you can that this problem is NOT worth solving now.
Consider: evidence quality, size of the affected segment, cheaper alternatives,
opportunity cost, and whether the stated cause is the real cause.
Then list the 3 pieces of evidence that would most change your mind.
```

### Research synthesis
```
Synthesize the sources in <paths/export>. Research questions: <questions>.
For every finding, cite the specific source items (IDs or quotes). Do not
include any claim you can't cite. Report counts precisely and say how you
counted. Separately list contradictions and findings that surprised you.
```

---

## Define

### Spec drafting
```
Using the template at templates/2-define/feature-spec.md, draft a spec for:
<bullets from the PO>.
Read the related code in <paths> so the spec reflects existing behavior and naming.
Do not invent requirements. Mark anything you inferred with [ASSUMPTION].
```

### Spec interrogation (ambiguity review). Run this on every spec.
```
You will implement the spec at <path>. Before any implementation, list every
question you would need answered, and every assumption you would otherwise
have to make. Read the relevant code to find conflicts with existing behavior.

Group by: (1) missing behavior/edge cases, (2) undefined names/values/errors,
(3) conflicts with existing code, (4) unmeasurable requirements,
(5) acceptance criteria that aren't testable.
For each item give: the question, why it matters, and your default if unanswered.
Do not include trivial questions.
```

### Example mapping
```
For each rule in §4 of <spec>, generate concrete Given/When/Then examples
including: happy path, each boundary value, each error state, and permission
variations. Flag any example where the spec doesn't determine the outcome.
```

---

## Design

### Current-state map
```
Map the parts of this codebase relevant to <spec path>. Report: modules
involved, existing patterns for similar features (with file paths), data
models touched, integration points, test coverage in those areas, and
constraints or tech debt that will affect the design. Be factual. Don't propose solutions yet.
```

### Options analysis
```
Given the spec <path> and the current-state map <path>, propose 2–3 genuinely
different design options (including the minimal one). For each: description,
pros, cons, effort, risk, and what would have to be true for it to be the best
choice. Check docs/adr/ and don't propose options already rejected without
addressing why. Recommend one and steelman the strongest alternative.
```

### Threat model pass
```
Perform a STRIDE analysis of the design at <path>. Identify trust boundaries,
entry points, and assets. For each threat: component, likelihood, impact, and a
concrete mitigation. If the feature uses LLMs, also assess prompt injection,
data leakage, excessive agency, and insecure output handling.
Output in the format of templates/3-design/threat-model.md.
```

---

## Plan

### Task decomposition
```
Decompose <spec> + <design> into agent-sized tasks using
templates/4-plan/task-breakdown.md. Rules: single concern per task; < 400
changed lines each; contracts first; separate acceptance-test task before
implementation for T2+; include flags, observability, docs, migrations, and
flag cleanup. Suggest a risk tier per task using <risk-tiers path>. Produce
the AC coverage table and flag any AC without a task.
```

### Task card generation
```
For task <T-n> in <breakdown path>, write a task card using
templates/4-plan/agent-task-card.md. Include exact file paths, the reference
implementation to follow, explicit out-of-scope items, and machine-runnable
acceptance checks.
```

---

## Build

### Plan before editing
```
Read the task card and the referenced files. Don't edit anything yet.
Propose: files to change, approach, tests to add, commands you'll run to
verify, and risks or open questions.
```

### Acceptance tests first (T2+)
```
Write failing tests for <AC-x..y> from <spec path>. Test behavior through
public interfaces only, not implementation details. Use existing test
utilities in <path>. Do not implement the feature. Show that the tests fail
for the right reason.
```

### Self-review
```
Review your full diff (git diff <base>...HEAD) as a skeptical senior reviewer.
Check against the task card and AGENTS.md. Report:
1. Any change outside the task's scope
2. Any modified/removed test assertions, and why
3. New dependencies
4. Error handling gaps, swallowed errors, edge cases from the spec not handled
5. Duplicated logic where an existing helper exists
6. Anything you're not confident about
Fix clear issues; list the rest for the human reviewer.
```

---

## Verify

### AI code review (run in a separate session from the author)
```
Review PR <ref> against the spec <path> and task card <path>. You did not
write this code. Prioritize: correctness bugs, spec deviations, security
issues, missing edge cases, weakened tests, and risky changes. For each
finding: file:line, severity (blocker/major/minor), evidence, and a suggested fix.
Do not comment on style that linters enforce. If you find nothing material, say so.
```

### Traceability check
```
For each acceptance criterion in <spec>, find the test(s) that verify it in
this branch. Output a table: AC, test file::name, whether the test truly
asserts the criterion (yes/partial/no). List ACs with no real test.
```

---

## Release

### Release notes
```
Generate release notes for <version> from merged PRs <range/list> and the
specs they link. Write three sections: user-facing (plain language, benefits),
support/internal (behavior changes, known issues, flags), and technical
(migrations, API changes, deprecations). Omit internal refactors from the user section.
```

### Pre-flight check
```
Using templates/7-release/release-plan.md, check readiness for <feature>:
verify flags exist with correct defaults, migrations are reversible or have a
documented plan, dashboards and alerts referenced in the plan exist, and the
runbook is updated. Report gaps only.
```

---

## Operate & Learn

### Incident triage
```
Alert: <alert>. Using logs <source>, recent deploys <list>, and traces <ref>,
propose the top 3 hypotheses ranked by evidence. For each: supporting and
contradicting evidence, how to confirm in <5 min, and the safest mitigation.
Do not run any write operations.
```

### Postmortem draft
```
Draft a postmortem using templates/8-operate-learn/postmortem.md from:
incident channel export <path>, deploy log <path>, alerts <path>. Build a
precise timeline with sources. Keep it blameless. For contributing factors,
consider spec gaps, verification gaps, context gaps, and process gaps.
Propose actions, each with a type (prevent/detect/mitigate).
```

### Context audit
```
Read AGENTS.md (and nested ones). Compare every statement to the current
codebase. List statements that are false, stale, or unverifiable, and
propose additions based on patterns you see that aren't documented. Keep
proposals concise. Context must stay under ~300 lines.
```
