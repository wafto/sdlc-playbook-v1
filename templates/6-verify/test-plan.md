# Test Plan — <Feature>

| | |
|---|---|
| **Owner** | <QA / TL> |
| **Spec** | <link> · **Design** <link> |
| **Risk tier** | T<0–4> |
| **Status** | Draft · Approved · Executed |

## 1. Scope
**In scope:**
**Out of scope:**

## 2. Strategy
| Level | Approach | Tooling | Author | Automated |
|-------|----------|---------|--------|-----------|
| Unit | | | Agent (reviewed) | Yes |
| Integration | | | Agent (reviewed) | Yes |
| Acceptance (from spec) | Written **before** implementation, read-only for implementing agent | | Separate task | Yes |
| Contract | | | | Yes |
| E2E | Critical journeys only | | | Yes |
| Performance | Against NFRs | | | |
| Security | SAST/DAST, threat model mitigations | | | |
| Accessibility | | | | |
| Exploratory | Charter-based, human | — | QA/PO | No |

## 3. Traceability
| AC / NFR | Test(s) | Level | Status |
|----------|---------|-------|--------|
| AC-1 | `path::test_name` | Acceptance | ☐ |
| AC-2 | | | |
| NFR-perf | | Perf | |

## 4. Test data
- Source: <synthetic / anonymized / factories>
- No production PII. Generation method: <...>

## 5. Environments
| Env | Purpose | Data |
|-----|---------|------|
| Local | | |
| CI | | |
| Staging | | |

## 6. Test integrity controls
- [ ] Acceptance tests authored in a separate task/session from implementation
- [ ] PRs modifying existing assertions require justification
- [ ] Mutation testing on: <critical modules>
- [ ] Changed-line coverage threshold: <e.g. 80%>

## 7. Exploratory charters
| Charter | Time box | Tester | Findings |
|---------|----------|--------|----------|
| Explore <area> with <resources> to discover <risks> | 45m | | |

## 8. Entry / exit criteria
**Entry:** builds green, feature behind flag in staging
**Exit:** all ACs traced and passing, no open blocker/major defects, NFRs met, exploratory done

## 9. Risks
| Risk | Mitigation |
|------|------------|
| | |
