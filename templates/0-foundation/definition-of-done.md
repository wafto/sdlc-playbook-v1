# Definition of Done — <Team>

A change is **done** when it's in production, verified, and someone other than
its author could maintain it. "Merged" is not done.

## Task (PR) level
- [ ] Acceptance checks in the task card pass
- [ ] Lint, typecheck, and full test suite green in CI
- [ ] New and changed behavior covered by tests; no unexplained assertion changes
- [ ] AI review findings addressed or dismissed with a reason
- [ ] Human review completed per risk tier
- [ ] Operator can explain every line of the diff
- [ ] No new dependencies unless approved in the task
- [ ] Docs updated where behavior or usage changed
- [ ] Observability added for new paths (logs/metrics/traces as per conventions)
- [ ] PR template fully completed

## Feature level
- [ ] All spec acceptance criteria verified and traced to tests or recorded manual checks
- [ ] Released to the target audience per the release plan
- [ ] Success and guardrail metrics observed through the bake period
- [ ] Runbook updated; alerts in place
- [ ] Release notes published
- [ ] Feature flag removal scheduled
- [ ] Spec updated to reflect what actually shipped
- [ ] Learnings captured in the retro; context files updated where needed

## AI feature extras
- [ ] Eval suite passing at agreed thresholds
- [ ] Model version pinned; kill switch and fallback tested
- [ ] Cost and latency monitored
