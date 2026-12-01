# Adoption Roadmap

Don't roll out the whole playbook at once. Adopt in stages, gated by evidence.

The templates (risk tiers, Definition of Done, PR template) describe the **end
state**. While adopting, a requirement whose stage you haven't reached yet is
relaxed: remove it from your copy of the template, and add it back when you
enter that stage. Keep your copies in sync with your current stage so the
written rules always match what the team actually does.

## Stage 1 — Foundation (weeks 1–3)
- Capture baseline metrics: reconstruct the trailing 4–8 weeks from git, CI, and
  incident history (see [Metrics](metrics.md#cadence))
- Make one repo agent-operable ([Foundation](0-foundation.md))
- Write `AGENTS.md`, agree on risk tiers and the AI usage policy
- Install the PR template
- AI review for T1+, run manually in a separate session with the
  "AI code review" prompt from the [prompt library](../templates/5-build/prompt-library.md)
- Autonomy: **L1–L2** on T0–T1 only

**Gate:** a new team member can complete a T1 task via agent without help.

## Stage 2 — Spec-driven (weeks 4–8)
- Adopt the feature spec + ambiguity review for all features
- Adopt task cards and the task breakdown
- Separate test authorship for T2+
- Autonomy: **L2** up to T2

**Gate:** agent first-pass acceptance is improving; change failure rate is not worse than baseline.

## Stage 3 — Verification-heavy (weeks 9–16)
- AI review automated in CI (replaces the manual run)
- Mutation testing on critical modules
- Evals for AI features
- Feature flags + staged rollout standard for T2+
- Autonomy: **L3** for T0–T1 (agent opens PRs from task cards)

**Gate:** review time is stable under higher PR volume; escaped defects are flat or down.

## Stage 4 — Closed loop (ongoing)
- Agents triage bugs and draft task cards
- Scheduled agent maintenance (deps, flags, docs drift)
- Monthly context audits
- Selective **L4** for T0 only (auto-merge docs, comments, and copy with green CI).
  Dependency updates are T1: agents open the PRs, humans merge them.
- Playbook itself revised quarterly from retros

## Common failure modes in adoption
- **Tool-first rollout.** Buying licenses without changing the process. You get
  faster typing and the same bottlenecks.
- **Skipping the baseline.** You'll have opinions instead of evidence.
- **Uniform autonomy.** Same rules for docs and for payments. That's either too slow or
  too risky.
- **No owner for context.** It rots within a quarter.
- **Ignoring reviewer load.** The first sign of trouble is reviewers quietly
  rubber-stamping. Watch PR size and review time.
