# Spec — <Feature Name>

<!--
The source of truth for BEHAVIOR. Written for humans AND agents.
Rules:
  - Behavior, not implementation.
  - Name everything exactly (fields, errors, events, copy).
  - Every acceptance criterion must be testable.
  - Lives in the repo: docs/specs/<feature>/spec.md. Update it when behavior changes.
-->

| | |
|---|---|
| **Spec ID** | SPEC-<nnn> |
| **Owner** | <PO> · **Tech** <TL> |
| **Status** | Draft · Ambiguity review · Approved · Implemented |
| **PRD** | <link> · **Design** <link> |
| **Risk tier** | T<0–4> |
| **Version** | <x.y> — see changelog at bottom |

## 1. Context
<!-- 3–5 sentences. Why this exists, who it's for. Enough for an agent to make sensible small decisions. -->

## 2. Scope
**In scope**
-

**Out of scope (non-goals)**
-

## 3. Glossary
| Term | Definition |
|------|------------|
| | |

## 4. Behavior

### 4.1 <Capability / rule name>
**Rule:** <precise statement of behavior>

**Examples**
| Given | When | Then |
|-------|------|------|
| <state> | <action> | <exact outcome> |
| <boundary case> | | |

### 4.2 <Next capability>
...

## 5. States
<!-- Enumerate every state the user or system can be in. -->
| State | Trigger | UI / response | Notes |
|-------|---------|---------------|-------|
| Empty | | | |
| Loading | | | |
| Success | | | |
| Partial | | | |
| Validation error | | | |
| Permission denied | | | |
| Not found | | | |
| Rate limited | | | |
| Upstream failure | | | |

## 6. Interfaces
<!-- Exact contracts. Link schemas in the repo where they exist. -->

### API
```
POST /v1/<resource>
Request:  { "field": "type — constraints" }
201:      { ... }
400:      { "error": "VALIDATION_FAILED", "fields": [...] }
409:      { "error": "<EXACT_CODE>" }
```

### Events
| Event name | When emitted | Payload |
|------------|--------------|---------|
| | | |

### Data
| Entity.field | Type | Constraints | Notes |
|--------------|------|-------------|-------|
| | | | |

### Copy / UI text
| Key | Text |
|-----|------|
| | |

## 7. Permissions
| Role | Can | Cannot |
|------|-----|--------|
| | | |

## 8. Non-functional requirements
| Category | Requirement (measurable) |
|----------|--------------------------|
| Performance | <e.g. p95 < 300 ms at 50 rps> |
| Scale | |
| Availability | |
| Security | |
| Privacy / data retention | |
| Accessibility | <e.g. WCAG 2.2 AA> |
| Observability | <required logs, metrics, alerts> |
| Compatibility | <browsers, API versions> |

## 9. Acceptance criteria
<!-- Numbered, testable, traceable. Each maps to ≥1 task and ≥1 test. -->
- [ ] **AC-1:** Given <...>, when <...>, then <...>.
- [ ] **AC-2:**
- [ ] **AC-3:**

## 10. Ambiguity review
<!-- Paste the questions from the spec-interrogation prompt, then resolve each one. -->
| # | Question raised | Resolution | By |
|---|-----------------|------------|----|
| 1 | | | |

## 11. Open questions / deferred decisions
| Question | Owner | Deferred because |
|----------|-------|------------------|
| | | |

## Changelog
| Version | Date | Change | Author |
|---------|------|--------|--------|
| 0.1 | | Initial draft | |
