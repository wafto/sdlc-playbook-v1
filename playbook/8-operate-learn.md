# Phase 8 — Operate & Learn

**Goal:** Keep the system healthy, respond to incidents, and feed what you learn
back into specs, context, tooling, and process so each cycle gets better.

This phase closes the loop. It's what makes the SDLC *AI-native* rather than
AI-assisted: the system that produces software improves itself over time.

## Operate

### Incident response with agents
| Step | Human | AI |
|------|-------|----|
| Detect | Acknowledges the page | Correlates alerts, groups related errors, links recent deploys |
| Triage | Declares severity, assigns IC | Summarizes logs and traces, proposes hypotheses ranked by evidence |
| Mitigate | **Decides** on rollback or flag-off and executes it | Prepares the rollback or fix PR; never executes production changes on its own |
| Communicate | Approves comms | Drafts status updates for each audience |
| Postmortem | Owns conclusions and actions | Builds the timeline from logs, chat, and deploys; drafts the postmortem |

**Rule:** In production, agents read and propose. Humans execute. That changes
only for well-tested, pre-approved automated remediations (for example auto-rollback
on an error-rate threshold).

### Routine operations
- Agents triage incoming bugs: reproduce, find the likely commit, label, and
  draft a task card. Humans confirm priority.
- Scheduled agent jobs: dependency updates (T1, with tests), flag cleanup,
  dead code reports, docs drift detection.

## Learn

### The feedback loop

Every learning should land in one of these places, or it gets lost:

| Learning | Goes into |
|----------|-----------|
| Agent repeatedly makes a mistake | `AGENTS.md` rule → better: lint rule, test, or hook |
| A spec gap caused rework | Spec template (add a prompt or section) |
| Escaped defect | Regression test + eval case (AI features) |
| Wrong architecture choice | New ADR superseding the old one |
| Incident | Runbook update + alert tuning + postmortem actions |
| Process friction | Playbook change (this repo) |

### Retros
Run a retro per feature (lightweight) and monthly per team. Use the
[retro template](../templates/8-operate-learn/retro.md). It includes
AI-specific prompts:
- Where did agents save the most time? Where did they cost the most?
- Which tasks needed the most correction, and why? (Usually: spec, context, or task size)
- What did we add to context or tooling to prevent repeats?
- Did review quality hold up under volume?

### Context maintenance
- Monthly: the tech lead reviews `AGENTS.md` against the current codebase. Delete stale
  rules, add new ones from retros.
- Ask an agent to audit context: "Read AGENTS.md and the codebase; list
  statements that are no longer true."

## Templates
- [Runbook](../templates/8-operate-learn/runbook.md)
- [Postmortem](../templates/8-operate-learn/postmortem.md)
- [Retro](../templates/8-operate-learn/retro.md)
- [Metrics scorecard](../templates/8-operate-learn/metrics-scorecard.md)
