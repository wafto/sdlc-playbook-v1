# Task <T-n>: <Imperative title, e.g. "Add duplicate-email check to signup">

<!--
The unit of work handed to an agent. Should be self-contained: an agent with
only this card + the repo (+ AGENTS.md) should be able to complete it.
Lives in the issue tracker or docs/plans/<feature>/tasks/. Paste it verbatim into the session.
-->

| | |
|---|---|
| **Feature / Spec** | <link to spec §section> |
| **Risk tier** | T<0–4> |
| **Autonomy** | L<0–4> |
| **Operator** | <name> |
| **Reviewer(s)** | <names> |
| **Depends on** | <T-x (merged)> |
| **Size target** | < <N> changed lines |

## Goal
<!-- 1–3 sentences. What will be true when this is done? -->

## Context
- Spec: `<docs/specs/feature/spec.md#4.2>`. Read §4.2 and AC-2.
- Design: `<docs/design/feature/design.md#5.3>`
- Relevant ADRs: `<docs/adr/0012-...md>`
- Reference implementation to follow: `<src/services/existing-similar.ts>`
- Files likely involved:
  - `<path>`
  - `<path>`

## Requirements
1. <Specific behavior, with exact names/codes from the spec>
2.
3.

## Constraints
- Do NOT modify: <public API / files outside scope / existing migrations>
- Do NOT add dependencies.
- Do NOT change existing test assertions. If one seems wrong, stop and report it.
- <Other: performance budget, backward compatibility, etc.>

## Out of scope
<!-- Tempting adjacent work the agent should NOT do. Note it in the PR instead. -->
-

## Acceptance checks
<!-- Machine-verifiable where possible. The agent must run these and show output. -->
- [ ] `<command to run specific tests>` passes
- [ ] Tests for AC-<n> (from T-<x>) pass without modification
- [ ] `<lint && typecheck>` clean
- [ ] <Manual check, e.g. "curl -X POST ... returns 409 with error EMAIL_TAKEN">

## Definition of done
- [ ] Acceptance checks pass
- [ ] New/changed behavior has tests
- [ ] Self-review done (see prompt library: "Self-review")
- [ ] PR opened using the template, linking this task

## Notes for the agent
- Propose a plan before editing (files, approach, tests). Wait for approval if autonomy ≤ L2.
- If something in this card conflicts with the codebase or spec, stop and ask.
