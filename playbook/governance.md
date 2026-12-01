# Governance & Security

Cross-cutting controls that apply in every phase. Keep this lightweight and
enforced by tooling wherever possible. Policy nobody reads protects nobody.

## Accountability
- Every merged change has a **human author of record** (the operator) and a
  **human approver** per tier.
- Agents never approve PRs or execute production changes. Agents never merge,
  with one exception: L4 auto-merge of T0 changes with green CI.
- Disclose AI involvement in PRs (template checkbox). This is for review
  calibration, not blame.

## Data & confidentiality
- Use only **approved tools and models** with contractual terms covering
  data retention and training use. See the [AI usage policy](../templates/0-foundation/ai-usage-policy.md).
- Never put secrets, credentials, production customer data, or regulated data
  (PHI, PCI, and so on) in prompts or context files.
- Use synthetic or anonymized data for agent-driven testing.
- Configure agents with deny rules for sensitive paths (`.env`, `secrets/`, key files).

## Agent execution safety
- Sandboxed execution (container, VM, or the tool's sandbox) for L2+ sessions
- Network egress limited where feasible
- Command allowlists; destructive commands (`rm -rf`, `git push --force`,
  `DROP`, cloud deletes) require a human
- No production credentials in agent environments, ever
- **Prompt injection awareness:** content agents read (issues, web pages,
  dependency READMEs, user data) can contain instructions. Agents with
  write access plus untrusted input plus network access is the dangerous combination.
  Limit at least one of the three.

## Supply chain
- New dependencies require explicit human approval in review
- Verify packages exist and are the intended ones. Agents can hallucinate
  package names, and attackers register them ("slopsquatting").
- Lockfiles committed; dependency scanning in CI
- License check for new dependencies

## Code provenance & IP
- Follow your organization's policy on AI-generated code and licensing
- Enable your tool's public-code-matching filters if available
- Don't paste third-party proprietary code into prompts without rights to do so

## Compliance mapping
For regulated environments, map controls to evidence the SDLC already produces:

| Control need | Evidence |
|--------------|----------|
| Change approval | PR reviews per tier, CODEOWNERS |
| Requirements traceability | Spec → task → PR → test links |
| Security review | Threat models, security review on T3+ |
| Testing evidence | CI logs, test plan, eval reports |
| Incident management | Postmortems, action items |
| AI system governance | AI usage policy, model inventory, eval reports |

## Risk register for AI-native development

| Risk | Mitigation |
|------|------------|
| Subtle bugs pass review due to volume | Small PRs, separated test authorship, mutation testing, tiered review |
| Hallucinated APIs or packages | Typecheck, CI build, dependency approval |
| Secrets leakage | Secret scanning, deny rules, no secrets in context |
| Prompt injection via untrusted content | Sandboxing, least privilege, human approval for external actions |
| Skill atrophy / loss of system understanding | Operators must explain diffs; rotate L0–L1 work; design reviews |
| Context drift | Owned AGENTS.md, monthly review, agent-driven audits |
| Vendor/model change alters behavior | Pin model versions for product features; evals gate upgrades |
| Over-reliance on single vendor | Keep context files tool-agnostic (AGENTS.md), avoid tool lock-in in process |
