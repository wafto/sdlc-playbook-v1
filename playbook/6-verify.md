# Phase 6 — Verify

**Goal:** Establish, with evidence, that the change does what the spec says,
nothing more, and that it is safe to release.

In an AI-native SDLC this is where most human effort should go. Generation
scales; trustworthy verification has to be built deliberately.

## Verification layers

Each layer catches what the previous one misses. Run cheap layers first.

| Layer | What it catches | Owner | Automated? |
|-------|-----------------|-------|-----------|
| 1. Static: format, lint, types, secret scan, dependency audit | Syntax, style, type errors, leaked secrets, vulnerable deps | CI | Yes |
| 2. Unit + integration tests | Logic errors, regressions | Agent writes, human reviews | Yes |
| 3. Spec acceptance tests | Behavior doesn't match the spec | Written from the spec, ideally *before* the implementation | Yes |
| 4. Architecture/contract checks | Boundary violations, breaking API changes | CI | Yes |
| 5. AI review | Logic bugs, edge cases, security smells, spec deviations | AI reviewer (different session/model than the author) | Yes |
| 6. Human review | Wrong approach, design drift, subtle correctness, maintainability, "should this exist?" | Human reviewer | No |
| 7. Evals (AI features only) | Quality regressions in non-deterministic output | QA / feature owner | Yes |
| 8. Exploratory / UAT | Usability, real-world flows, things nobody specified | PO / QA | Partly |

## Entry gate
- PR opened with the template filled in, CI green

## Exit gate (merge)
- [ ] All automated layers pass
- [ ] AI review findings addressed or explicitly dismissed with a reason
- [ ] Human review per tier (see [risk tiers](../templates/0-foundation/risk-tiers.md))
- [ ] Every acceptance criterion traced to a test or a manual verification record
- [ ] No unexplained test modifications

## Test integrity rules

Agents optimize for "tests pass." Protect the meaning of tests:

1. **Separate test authorship for T2+.** Acceptance tests come from the spec in
   a separate task or session, are reviewed by a human, and are then treated as
   read-only by the implementing agent.
2. **Flag test diffs.** Any PR that modifies existing assertions must explain
   why in the PR description. Reviewers check these first.
3. **Mutation testing** on critical modules (on a schedule if per-PR is too
   slow) reveals tests that execute code without actually checking it.
4. **Coverage is a floor, not a goal.** Watch coverage on *changed lines*, not
   overall percentage.

## Human review: what to focus on

AI review handles the mechanical checks well. Human reviewers should spend their attention on:

1. **Does this solve the right problem?** Compare to the spec, not just the task.
2. **Is the approach right?** Is it consistent with the design and ADRs, and does it follow existing patterns?
3. **What's missing?** Error handling, edge cases, observability, migration and rollback.
4. **Test changes.** Were assertions weakened?
5. **Blast radius.** What else could this break? Are there new dependencies?
6. **Could I debug this at 3 a.m.?** If not, it isn't ready.

Use the [review checklist](../templates/6-verify/review-checklist.md).

**Review load management:** if PRs are too big to review properly, the fix is
in Plan (smaller tasks), not Verify (faster skimming). Reviewers should reject
oversized PRs rather than rubber-stamp them.

## Evals for AI features

If the product itself uses LLMs, unit tests aren't enough. Outputs are
non-deterministic and quality is a distribution, not a boolean.

- Build an **eval set** from real (anonymized) inputs, including known-hard
  cases and past failures
- Define **graders**: exact match, rule-based checks, model-graded rubrics, and human spot-checks
- Set **thresholds** that block merge (for example "no regression > 2 pts on core set")
- Run evals on every prompt, model, or retrieval change, not just code changes
- Every production failure becomes a new eval case

Use the [eval plan template](../templates/6-verify/eval-plan.md).

## Templates
- [Test plan](../templates/6-verify/test-plan.md)
- [Eval plan](../templates/6-verify/eval-plan.md)
- [Pull request template](../templates/6-verify/pull-request-template.md)
- [Review checklist](../templates/6-verify/review-checklist.md)
