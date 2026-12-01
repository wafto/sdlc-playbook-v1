# Threat Model — <Feature / System>

| | |
|---|---|
| **Author** | <name> |
| **Security reviewer** | <name> |
| **Date** | <YYYY-MM-DD> |
| **Design** | <link> |
| **Risk tier** | T3 / T4 |

## 1. Scope
<!-- What's being modeled. What's explicitly out of scope. -->

## 2. Data flow diagram
```mermaid
flowchart LR
  subgraph Untrusted
    U[User/Browser]
    X[3rd-party webhook]
  end
  subgraph Trust boundary: our infra
    A[API] --> S[Service] --> D[(DB)]
  end
  U -- HTTPS --> A
  X -- HTTPS + signature --> A
```

## 3. Assets
| Asset | Sensitivity | Where it lives |
|-------|-------------|----------------|
| | | |

## 4. Entry points & trust boundaries
| Entry point | Who can reach it | Auth | Input validated where |
|-------------|------------------|------|-----------------------|
| | | | |

## 5. Threats (STRIDE)
| ID | Category | Threat | Component | Likelihood | Impact | Mitigation | Status |
|----|----------|--------|-----------|------------|--------|------------|--------|
| T1 | Spoofing | | | L/M/H | L/M/H | | Open/Mitigated/Accepted |
| T2 | Tampering | | | | | | |
| T3 | Repudiation | | | | | | |
| T4 | Information disclosure | | | | | | |
| T5 | Denial of service | | | | | | |
| T6 | Elevation of privilege | | | | | | |

## 6. AI-specific threats (if the feature uses LLMs or agents)
| Threat | Applies? | Mitigation |
|--------|----------|------------|
| Prompt injection (direct / indirect via retrieved content) | | |
| Sensitive data leakage via model output | | |
| Excessive agency (model can trigger actions) | | |
| Insecure output handling (model output rendered/executed) | | |
| Training/eval data poisoning | | |
| Cost exhaustion (token abuse) | | |

## 7. Security requirements → tasks
<!-- Each mitigation becomes a task or acceptance criterion. -->
| Mitigation | Task / AC |
|------------|-----------|
| | |

## 8. Residual risk & acceptance
<!-- Risks accepted, by whom, and why. -->

## Sign-off
- [ ] Security reviewer
- [ ] Tech lead
