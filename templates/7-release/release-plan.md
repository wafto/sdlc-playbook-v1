# Release Plan — <Feature / Version>

| | |
|---|---|
| **Release owner** | <name> |
| **Risk tier** | T<0–4> |
| **Feature flag(s)** | `<flag>` (default: off) |
| **Target dates** | <start> → <GA> |
| **Spec / design** | <links> |

## 1. What's shipping
<!-- Summary + linked PRs. -->

## 2. Irreversible / high-risk operations
| Operation | Reversible? | Plan | Approved by |
|-----------|-------------|------|-------------|
| <e.g. backfill of orders.status> | No | Snapshot before; dry-run on staging copy | |

## 3. Pre-flight checklist
- [ ] All tasks merged; DoD met
- [ ] Migrations run on staging with production-like data volume
- [ ] Flags created with correct defaults in every environment
- [ ] Dashboards exist: <link>
- [ ] Alerts configured: <list>
- [ ] Runbook updated: <link>
- [ ] Support and docs briefed; release notes drafted
- [ ] Rollback tested (T3+) / rehearsed (T4)
- [ ] AI features: evals passing, model pinned, kill switch tested, cost alerts set

## 4. Rollout stages
| Stage | Audience | Duration (bake) | Advance if | Rollback if |
|-------|----------|-----------------|------------|-------------|
| 0 | Internal / staff | <1 day> | No new errors; key flow works | Any P1/P2 |
| 1 | <5%> | <2 days> | Error rate ≤ baseline + <x>%; p95 ≤ <y> ms | Error rate > <z>% |
| 2 | <25%> | <2 days> | Success metric trending right | Guardrail metric worse by > <x> |
| 3 | 100% (GA) | — | | |

## 5. Metrics to watch
| Metric | Type | Baseline | Threshold | Dashboard |
|--------|------|----------|-----------|-----------|
| Error rate | Guardrail | | | |
| p95 latency | Guardrail | | | |
| <Success metric> | Success | | | |
| Cost / request (AI) | Guardrail | | | |

## 6. Rollback procedure
1. <Flag off: `<command / UI path>`>
2. <If code rollback needed: revert PR <x>, deploy>
3. <If data affected: restore procedure / forward-fix plan>
4. Notify <channel>

**Rollback decision owner:** <name>. Anyone can call a rollback; the owner can't veto it during an incident.

## 7. Communications
| Audience | Message | Channel | When | Owner |
|----------|---------|---------|------|-------|
| Users | Release notes | | GA | |
| Support | Behavior changes, FAQ | | Stage 1 | |
| Internal | Announcement | | Stage 0 | |

## 8. Go / no-go (T3+)
| Stage | Date | Decision | By | Notes |
|-------|------|----------|----|-------|
| | | | | |

## 9. Post-release
- [ ] GA confirmed, metrics stable
- [ ] Flag cleanup task scheduled: <T-x, date>
- [ ] Spec updated to match shipped behavior
- [ ] Retro scheduled
