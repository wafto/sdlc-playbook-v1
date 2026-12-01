# Postmortem — <Short title>

<!-- Blameless. Focus on systems, not individuals. "The AI did it" is not a root cause. Ask why the system let it through. -->

| | |
|---|---|
| **Date of incident** | <YYYY-MM-DD> |
| **Severity** | SEV<1–4> |
| **Duration** | <detected → resolved> |
| **Incident commander** | <name> |
| **Author(s)** | <names> |
| **Status** | Draft · Reviewed · Actions complete |

## 1. Summary
<!-- 3–4 sentences: what happened, impact, how resolved. -->

## 2. Impact
- Users affected:
- Duration of impact:
- Data impact:
- Revenue / SLA impact:

## 3. Timeline (UTC)
<!-- Agent can draft from logs/chat/deploys; human verifies. Cite sources. -->
| Time | Event | Source |
|------|-------|--------|
| | Change deployed (PR #) | |
| | First alert | |
| | Acknowledged | |
| | Mitigation applied | |
| | Resolved | |

## 4. Detection
- How detected: <alert / customer / internal>
- Time to detect:
- Could we have detected it sooner? How?

## 5. Root cause & contributing factors
<!-- Ask "why" until you reach something systemic. Classify each factor. -->
| Factor | Category |
|--------|----------|
| | Spec gap · Design · Implementation · Test gap · Review gap · Context gap · Release process · Monitoring · External |

### AI-native lens
- Was the change agent-generated? At what autonomy level?
- Was the tier and autonomy level appropriate for the area touched?
- Did tests exist for this behavior? Were any weakened in the causal PR?
- Was the PR a reviewable size? How long was review?
- Was the relevant knowledge in AGENTS.md, spec, or ADRs? If it was, why wasn't it followed?

## 6. What went well

## 7. What went poorly

## 8. Where we got lucky

## 9. Action items
| Action | Type | Owner | Due | Ticket |
|--------|------|-------|-----|--------|
| <Regression test for X> | Prevent | | | |
| <Lint rule / AGENTS.md rule> | Prevent | | | |
| <Alert on Y> | Detect | | | |
| <Raise tier for path Z> | Prevent | | | |
| <Runbook update> | Mitigate | | | |

## 10. Learning loop updates
- [ ] AGENTS.md / context updated: <diff link>
- [ ] Risk tier mapping updated: <diff link>
- [ ] Spec updated: <link>
- [ ] Eval case added (AI features): <link>
- [ ] Runbook updated: <link>
