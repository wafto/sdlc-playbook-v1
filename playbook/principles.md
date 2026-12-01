# Principles, Roles, and Autonomy

## Core principles

1. **Humans own intent and accountability; agents own execution.**
   Every merged change has a named human who understands it well enough to
   defend it in an incident review. "The AI wrote it" is never an answer.

2. **Spec before code.** If you can't write down what "done" looks like, an
   agent can't build it and you can't verify it. Ambiguity is the leading
   cause of wasted agent cycles.

3. **Verification sets the ceiling on autonomy.** An agent can be trusted with
   exactly as much as your tests, types, linters, evals, and reviews can catch.
   Invest in verification before you invest in more autonomy.

4. **Small, verifiable units of work.** One task → one PR → one reviewable
   concern. Large agent diffs get rubber-stamped, and rubber-stamped diffs
   cause incidents.

5. **Context is a product.** `AGENTS.md`, specs, ADRs, and runbooks are
   maintained like code. Every repeated agent mistake should become a line in
   context, a lint rule, or a test, so it doesn't happen again.

6. **Make the right thing the easy thing.** Encode standards in tooling
   (formatters, linters, CI, hooks, templates), not only in prose. Agents follow
   executable rules more reliably than written ones. So do humans.

7. **Proportional process.** Ceremony scales with risk, not with habit. A typo
   fix and a payments migration don't get the same process.

8. **Measure outcomes, not output.** Lines generated and "% AI-written code"
   are vanity metrics. Track lead time, change failure rate, rework, and
   escaped defects.

---

## Roles

Roles, not job titles. One person can hold several.

| Role | Responsibility in an AI-native team |
|------|-------------------------------------|
| **Product Owner** | Owns the problem, the PRD, and acceptance. Decides what *not* to build. |
| **Tech Lead / Architect** | Owns the design, ADRs, risk tiering, and the context files. Reviews tier-3+ changes. |
| **Engineer (Agent Operator)** | Turns specs into agent tasks, runs and steers agent sessions, reviews output, owns the merge. Spends more time specifying and reviewing and less time typing. |
| **Reviewer** | A human other than the operator. Required for T1+; optional for T0. |
| **QA / Quality Engineer** | Owns the test strategy, eval suites, and verification infrastructure. This role becomes *more* important, not less. |
| **Security / Platform** | Owns guardrails: sandboxing, secrets, permissions, model and data policy. |
| **AI Agents** | Research, drafting, decomposition, implementation, testing, first-pass review, documentation, triage. Never final approvers. |

---

## Risk tiers

Classify every task at planning time. The tier drives autonomy, review, and
release requirements. Full rubric: [templates/0-foundation/risk-tiers.md](../templates/0-foundation/risk-tiers.md).

| Tier | Examples | Max autonomy | Human review | Release |
|------|----------|--------------|--------------|---------|
| **T0 Trivial** | Docs, copy, comments, dev tooling | L3 | Optional / async | Normal |
| **T1 Low** | Isolated UI, internal tools, tests, refactors with full coverage | L3 | 1 reviewer, standard | Normal |
| **T2 Medium** | New features in established patterns, API additions, non-critical data changes | L2 | 1 reviewer, full checklist | Feature flag |
| **T3 High** | Auth, payments, PII, migrations, public API contracts, infra | L1 | 2 reviewers incl. code owner | Flag + staged rollout |
| **T4 Critical** | Security controls, crypto, compliance logic, irreversible data ops | L0–L1 | Code owner + security | Staged + explicit go/no-go |

## Autonomy levels

| Level | Name | What the agent does | What the human does |
|-------|------|---------------------|---------------------|
| **L0** | Assist | Answers questions, suggests snippets | Writes the code |
| **L1** | Pair | Edits code with step-by-step approval | Approves each change, steers continuously |
| **L2** | Delegate | Completes a scoped task end-to-end in a session, runs tests | Reviews the full diff before PR, iterates |
| **L3** | Autonomous | Picks up a task card, opens a PR, responds to CI and review comments | Reviews the PR and merges |
| **L4** | Fleet | Multiple agents in parallel, orchestrated, with auto-merge for T0 | Audits samples, owns the system |

**Rule:** a task's autonomy level is the *minimum* of (a) the tier's max and
(b) the verification strength for the area being touched. Weak tests in the
billing module mean L1 there, whatever the tier table says.

---

## Right-sizing the process

| Change size | Phases | Artifacts |
|-------------|--------|-----------|
| **Patch** (bug fix, small tweak, T0–T1) | Plan → Build → Verify → Release | Agent task card (can live in the issue), PR template |
| **Feature** (days–weeks, T1–T3) | All phases, Discover may be light | Problem brief, spec, design (if needed), task breakdown, PR template, release plan |
| **Initiative** (multi-team, new system, T3–T4) | All phases, full depth | Everything, plus ADRs and threat model |

When in doubt, write the spec. It's the cheapest artifact with the highest
leverage.

---

## Anti-patterns to watch for

- **Vibe-merging.** Approving large agent diffs because tests are green. Green
  tests written by the same agent that wrote the code prove less than you think.
- **Spec-after-code.** Generating the spec from the implementation, so it
  justifies whatever was built.
- **Context rot.** `AGENTS.md` written once and never updated, so it now
  contradicts the codebase.
- **Prompt heroics.** One person's private prompt tricks instead of shared,
  versioned task cards and context.
- **Autonomy creep.** Raising agent autonomy because it "has been fine lately"
  without improving verification.
- **Review fatigue.** Humans become the bottleneck and start skimming. The fix
  is smaller PRs and better automated checks, not less review.
- **Skill atrophy.** Engineers who can no longer debug what agents built. Keep
  humans doing L0–L1 work in critical areas on purpose.
