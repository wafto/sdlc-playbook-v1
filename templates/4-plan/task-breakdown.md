# Task Breakdown — <Feature>

| | |
|---|---|
| **Spec** | <link> · **Design** <link> |
| **Planner** | <name> |
| **Date** | <YYYY-MM-DD> |
| **Feature flag** | `<flag_name>` |

## Sequencing
```mermaid
flowchart LR
  T1[T-1 Contracts] --> T2[T-2 Acceptance tests]
  T1 --> T3[T-3 Service logic]
  T1 --> T4[T-4 UI]
  T2 --> T3
  T3 --> T5[T-5 Wiring + flag]
  T4 --> T5
  T5 --> T6[T-6 Observability + runbook]
```

## Tasks
<!--
Tier: T0–T4 (see risk-tiers.md). Autonomy: L0–L4.
Size: S (<100 lines) · M (100–400) · L (>400, split it).
Parallel: which tasks can run concurrently in separate worktrees.
-->
| ID | Title | Covers AC | Tier | Autonomy | Size | Depends on | Parallel with | Operator | Reviewer(s) | Status |
|----|-------|-----------|------|----------|------|------------|---------------|----------|-------------|--------|
| T-1 | Define API schema + types | AC-1..4 | T2 | L2 | S | — | — | | | |
| T-2 | Acceptance tests from spec (failing) | AC-1..4 | T2 | L2 | M | T-1 | T-4 | | | |
| T-3 | Implement service logic | AC-1,2 | T2 | L2 | M | T-1, T-2 | T-4 | | | |
| T-4 | UI components + states | AC-3 | T1 | L3 | M | T-1 | T-2, T-3 | | | |
| T-5 | Wire endpoint + feature flag | AC-4 | T2 | L2 | S | T-3, T-4 | — | | | |
| T-6 | Metrics, alerts, dashboard, runbook | NFR | T1 | L3 | S | T-5 | — | | | |
| T-7 | Remove feature flag (post-GA) | — | T1 | L3 | S | GA | — | | | Scheduled |

## Coverage check
<!-- Every acceptance criterion and NFR must map to ≥1 task. Have an agent generate this and verify it. -->
| AC / NFR | Tasks | Covered? |
|----------|-------|----------|
| AC-1 | T-2, T-3 | ✅ |
| AC-2 | | |
| NFR-perf | | |

## Commonly forgotten work
- [ ] Data migration / backfill
- [ ] Feature flag creation and cleanup
- [ ] Observability (logs, metrics, alerts, dashboard)
- [ ] Docs (user-facing, API, internal)
- [ ] Runbook update
- [ ] Permissions / roles config
- [ ] Analytics events for success metrics
- [ ] Security mitigations from the threat model
- [ ] Load/perf test if NFRs require it

## Risks & notes
-
