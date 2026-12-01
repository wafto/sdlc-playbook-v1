# Metrics

Measure whether AI is making the **delivery system** better, not whether it is
being used. Usage metrics tell you about adoption; they say nothing about value.

## Core (DORA): outcomes
| Metric | Why |
|--------|-----|
| Lead time for changes | Does the whole system move faster, not just coding? |
| Deployment frequency | Are we shipping smaller, more often? |
| Change failure rate | Is speed costing quality? **The key counterweight.** |
| Time to restore | Can we still debug and fix what we've shipped? |

## AI-native: diagnostics
| Metric | Healthy signal | Warning signal |
|--------|----------------|----------------|
| **PR cycle time split** (open → first review → merge) | Review time stable as volume grows | Review time climbing → review bottleneck |
| **PR size** (median changed lines) | Stable or shrinking | Growing → decomposition is failing |
| **Rework rate** (code changed again within 21 days) | Flat or down | Rising → quality or spec problems |
| **Agent first-pass acceptance** (task PRs merged with ≤1 round of changes) | Rising over time | Low → spec, context, or task-size problems |
| **Escaped defects by origin** (spec gap / design / impl / test gap) | Spec gaps falling | Impl defects rising → verification weak |
| **Test modification rate** (PRs that weaken assertions) | Low, always explained | Unexplained → test integrity problem |
| **Spec ambiguity count** (questions raised in ambiguity review) | Falling over time | Flat → spec writing isn't improving |
| **Context updates per month** | Steady trickle | Zero → learning loop is broken |

## Don't use as targets
- % of code written by AI
- Lines of code or PR count per engineer
- Tokens and sessions per engineer (useful for cost tracking, harmful as a goal)

Goodhart's law applies doubly when agents can trivially inflate any output metric.

## Cadence
- Weekly: team glances at the PR flow metrics
- Monthly: [metrics scorecard](../templates/8-operate-learn/metrics-scorecard.md) reviewed in the retro
- Quarterly: compare to baseline; adjust autonomy levels and investment in verification

**Baseline first.** Capture 4–8 weeks of these metrics *before* changing the
process, or you'll never know whether it helped. Most DORA and PR-flow metrics
can be reconstructed from git, CI, and incident history, so pull the trailing
4–8 weeks during Stage 1 of [adoption](adoption.md) rather than waiting. Metrics
that only exist once the process does (first-pass acceptance, ambiguity count)
start at zero and baseline from their first month.
