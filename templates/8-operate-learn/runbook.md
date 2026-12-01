# Runbook — <Service / Feature>

<!-- docs/runbooks/<service>.md. Written for a tired human at 3 a.m. AND for a triage agent. -->

| | |
|---|---|
| **Owner team** | <team> · On-call: <rotation link> |
| **Tier** | T<0–4> |
| **Last verified** | <YYYY-MM-DD> (runbooks rot; verify quarterly) |
| **Dashboards** | <links> |
| **Logs / traces** | <links + example queries> |

## 1. What it does
<!-- 3 sentences. Dependencies upstream and downstream. -->

```mermaid
flowchart LR
  Upstream --> ThisService --> DB[(DB)]
  ThisService --> Downstream
```

## 2. Key metrics & normal ranges
| Metric | Normal | Alert threshold |
|--------|--------|-----------------|
| Error rate | | |
| p95 latency | | |
| Queue depth | | |

## 3. Alerts → actions
### Alert: `<AlertName>`
- **Means:** <what's happening>
- **Impact:** <who is affected>
- **Check first:**
  1. Recent deploys / flag changes: `<command or link>`
  2. Dependency health: `<link>`
  3. `<log query>`
- **Mitigate:**
  - Flag off: `<flag>` via `<how>`
  - Roll back: `<command>`
  - Scale: `<command>`
- **Escalate to:** <team/person> if <condition>

### Alert: `<Next>`
...

## 4. Common operations
| Operation | Command / steps | Risk | Approval needed |
|-----------|-----------------|------|-----------------|
| Restart | | Low | No |
| Replay dead-letter queue | | Medium | On-call lead |
| Data fix | | High | Owner + 2nd person |

## 5. Agent permissions in this service
<!-- What triage agents may do. Default: read-only. -->
- Allowed: read logs, metrics, traces, recent deploys; draft PRs; draft comms
- Not allowed: any write to production, flag changes, scaling, data changes

## 6. Known failure modes
| Symptom | Cause | Fix |
|---------|-------|-----|
| | | |

## 7. Contacts & dependencies
| Dependency | Owner | Status page |
|------------|-------|-------------|
| | | |
