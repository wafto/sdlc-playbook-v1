<!-- Copy to .github/pull_request_template.md -->

## What & why
<!-- 1–3 sentences. Link the task and spec. -->
Task: <T-n link> · Spec: <link §section>

## Risk
- **Tier:** T0 / T1 / T2 / T3 / T4
- **Blast radius:** <what could break>
- **Rollback:** revert / flag `<name>` off / <documented plan>

## Changes
<!-- Bullet the meaningful changes. Reviewers read this before the diff. -->
-

## Verification
<!-- Evidence, not claims. Paste commands and results or link CI. -->
- [ ] Acceptance checks from task card: <output / link>
- [ ] Tests added/updated: <list>
- [ ] Manual verification: <what you did>

## Test changes
<!-- REQUIRED if any existing assertion was modified or removed. -->
- [ ] No existing assertions modified
- [ ] Assertions modified. Justification:

## AI involvement
- [ ] No significant AI involvement
- [ ] AI-assisted (L0–L1): completions/pairing
- [ ] AI-delegated (L2–L3): agent implemented, I reviewed every line
- Tool/model: <e.g. Claude Code / claude-opus-x>
- [ ] AI review run; findings addressed or dismissed below

<details><summary>AI review findings dismissed (and why)</summary>

-

</details>

## Checklist
- [ ] I can explain every line of this diff
- [ ] Scope matches the task card; out-of-scope findings listed below
- [ ] No new dependencies (or approved: <which, why>)
- [ ] No secrets, PII, or credentials
- [ ] Docs / runbook updated if behavior changed
- [ ] Observability added for new paths

## Out-of-scope findings / follow-ups
-
