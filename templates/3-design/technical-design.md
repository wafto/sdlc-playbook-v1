# Technical Design — <Feature / System>

| | |
|---|---|
| **Author** | <name> |
| **Reviewers** | <TL, security, affected owners> |
| **Status** | Draft · In review · Approved · Superseded |
| **Spec** | <link> |
| **Risk tier** | T<0–4> |
| **ADRs** | <links> |

## 1. Summary
<!-- The approach in one paragraph. A reader should know the decision without reading further. -->

## 2. Requirements recap
<!-- Link the spec. List only requirements that drive design decisions (especially non-functionals). -->

## 3. Current state
<!-- AI-assisted codebase map: relevant modules, existing patterns, constraints. Verify it. -->
- Relevant modules:
- Existing patterns to follow: <path/to/reference>
- Constraints / tech debt in the area:

## 4. Options considered
| Option | Description | Pros | Cons | Effort | Risk |
|--------|-------------|------|------|--------|------|
| A | | | | | |
| B | | | | | |
| C (do minimal) | | | | | |

**Spike results** (if any): <link, findings>

## 5. Proposed design

### 5.1 Architecture
```mermaid
flowchart LR
  Client --> API --> Service --> DB[(Database)]
  Service --> Queue --> Worker
```

### 5.2 Components & responsibilities
| Component | Responsibility | New / Changed |
|-----------|----------------|---------------|
| | | |

### 5.3 Contracts
<!-- Commit these to the repo BEFORE implementation tasks start. -->
- API schema: <path or inline>
- Events: <path or inline>
- Internal interfaces / types: <path>

### 5.4 Data model & migrations
```sql
-- proposed schema changes
```
- Migration strategy: <expand/contract, backfill plan, online vs offline>
- Reversibility: <how to roll back>

### 5.5 Key flows
```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant S as Service
  U->>A: request
  A->>S: call
  S-->>A: result
  A-->>U: response
```

### 5.6 Error handling & failure modes
| Failure | Detection | Behavior | Recovery |
|---------|-----------|----------|----------|
| | | | |

## 6. Cross-cutting concerns
- **Security:** <authn/z, input validation, secrets; threat model link for T3+>
- **Privacy:** <PII touched, retention, access>
- **Performance:** <expected load, hot paths, caching>
- **Observability:** <logs, metrics, traces, alerts, dashboards>
- **Feature flags:** <flag names, default, cleanup plan>
- **Backward compatibility:** <API versions, clients, data>

## 7. Testing strategy
| Level | What | Notes |
|-------|------|-------|
| Unit | | |
| Integration | | |
| Contract | | |
| E2E | | |
| Performance | | |
| Evals (AI features) | | |

## 8. Rollout & rollback
<!-- High level. The detailed plan goes in the release plan. -->

## 9. Implementation guidance for agents
<!-- Short, explicit instructions that go into task cards. -->
- Follow the pattern in: `<path>`
- Do not: <e.g. add new DB access outside repositories/>
- Contracts are fixed. Changes require a design update.

## 10. Open questions & risks
| Item | Owner | Status |
|------|-------|--------|
| | | |

## Approval
- [ ] Tech lead
- [ ] Security (T3+)
- [ ] Affected owners
