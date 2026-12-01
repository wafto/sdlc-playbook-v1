# Phase 7 — Release

**Goal:** Get verified changes to users safely, observably, and reversibly.

Higher throughput means more changes reaching production. The release process
has to make each one **small, observable, and reversible**. That's what lets a
team move fast without breaking more things.

## Principles
- **Decouple deploy from release.** Deploy continuously behind feature flags;
  release by flipping flags for widening audiences.
- **Every release has a rollback plan** that's been thought through, not assumed.
- **Observability ships with the feature.** Logs, metrics, alerts, and
  dashboards are tasks in the plan, not afterthoughts.
- **Irreversible operations get explicit gates.** Data migrations, deletions,
  and external contract changes need a human go/no-go.

## Release strategy by tier

| Tier | Strategy |
|------|----------|
| T0–T1 | Continuous deploy on merge. Automated smoke tests. |
| T2 | Behind a flag. Internal → % rollout → GA. Monitor key metrics between steps. |
| T3 | Flag + staged rollout with explicit metric gates. Named release owner. Rollback rehearsed for migrations. |
| T4 | Staged with an explicit go/no-go meeting at each stage. Security sign-off. Change freeze windows respected. |

## Entry gate
- All tasks merged; verify exit gates met

## Exit gate
- [ ] Rolled out to the target audience
- [ ] Success and guardrail metrics stable through the bake period
- [ ] Release notes published
- [ ] Runbook updated
- [ ] Flag cleanup task scheduled (stale flags are debt)

## Steps

| Step | Human | AI |
|------|-------|----|
| 1. Release plan | Release owner sets stages, gates, and the rollback trigger | Drafts the plan from the spec, design, and changes; lists migrations and irreversible ops |
| 2. Pre-flight | Go/no-go (T3+) | Runs the checklist: migrations tested, flags configured, dashboards exist, alerts wired |
| 3. Rollout | Advances stages | Monitors metrics and error logs between stages; summarizes anomalies |
| 4. Release notes | Approves | Generates from merged PRs + spec, written for each audience (users, support, internal) |
| 5. Post-release | Confirms GA | Watches for new errors; opens issues with traces |

## AI-specific release concerns
If the feature uses LLMs:
- Pin model versions. A provider's model update is a release you didn't plan.
- Monitor cost per request and latency, not just errors.
- Have a kill switch and a non-AI fallback path.
- Log inputs and outputs (with PII handling) so you can turn failures into eval cases.

## Templates
- [Release plan](../templates/7-release/release-plan.md)
- [Release notes](../templates/7-release/release-notes.md)
