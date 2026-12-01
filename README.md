# AI-Native SDLC Playbook

A working playbook for building software where AI agents do a large share of the
execution and humans own intent, judgment, and accountability.

This is not "the old SDLC plus a chatbot." Three things change when agents write
most of the code:

1. **The spec becomes the primary artifact.** Code is increasingly a derivative
   of well-written intent. Ambiguity that a senior engineer would silently
   resolve becomes a defect when an agent resolves it.
2. **Verification becomes the bottleneck.** Generation is cheap; knowing that
   generated output is correct is not. Autonomy can never exceed the strength of
   your verification.
3. **Context is infrastructure.** What the agent knows about your system
   (conventions, architecture, gotchas) is a maintained asset, versioned in the
   repo, and improved every cycle.

---

## The Cycle

```
        ┌──────────────────────────────────────────────────────────────┐
        │                     8. OPERATE & LEARN                       │
        │  telemetry, incidents, retros → update context & specs       │
        └──────────────▲───────────────────────────────────┬───────────┘
                       │                                   │
   7. RELEASE ◄── 6. VERIFY ◄── 5. BUILD ◄── 4. PLAN ◄── 3. DESIGN ◄── 2. DEFINE ◄── 1. DISCOVER
   flags,        tests, evals,   agent        agent-sized   ADRs, tech     PRD, spec,     problem,
   rollout,      AI + human      loops,       tasks, deps,  design,        acceptance     evidence,
   rollback      review          context      risk tiers    threat model   criteria       bets
```

Every phase has an **entry gate**, **exit gate**, **owner**, and **templates**.
Small changes compress phases (see [Right-sizing](playbook/principles.md#right-sizing-the-process));
they never skip verification.

| # | Phase | Guide | Key templates | Human owns | AI does |
|---|-------|-------|---------------|-----------|---------|
| 0 | Foundation | [Principles](playbook/principles.md), [Foundation](playbook/0-foundation.md) | AGENTS.md, AI usage policy, risk tiers, DoD | Policy, tiers, guardrails | Drafts context files from codebase |
| 1 | Discover | [Discover](playbook/1-discover.md) | Problem brief, research synthesis | Problem choice, bet sizing | Research synthesis, data pulls, prototypes |
| 2 | Define | [Define](playbook/2-define.md) | PRD, feature spec | Intent, scope, acceptance | Drafts, gap/ambiguity analysis |
| 3 | Design | [Design](playbook/3-design.md) | Technical design, ADR, threat model | Architecture decisions | Options analysis, codebase mapping |
| 4 | Plan | [Plan](playbook/4-plan.md) | Task breakdown, agent task card | Sequencing, risk tiering | Decomposition draft, estimates |
| 5 | Build | [Build](playbook/5-build.md) | Session brief, prompt patterns | Steering, unblocking | Implementation + tests |
| 6 | Verify | [Verify](playbook/6-verify.md) | Test plan, eval plan, PR template, review checklist | Final review & merge | Tests, self-review, AI review |
| 7 | Release | [Release](playbook/7-release.md) | Release plan, release notes | Go/no-go | Notes, checklists, monitoring setup |
| 8 | Operate & Learn | [Operate & Learn](playbook/8-operate-learn.md) | Runbook, postmortem, retro, metrics | Priorities, accountability | Triage, analysis, context updates |

Cross-cutting: [Governance & security](playbook/governance.md) · [Metrics](playbook/metrics.md) · [Adoption roadmap](playbook/adoption.md)

---

## Repository layout

```
playbook/                 The guides (read once, refer back)
  principles.md           Principles, roles, risk tiers, autonomy levels
  0-foundation.md … 8-operate-learn.md
                          One guide per phase; number matches the phase and template folder
  governance.md, metrics.md, adoption.md
                          Cross-cutting guides
templates/                Copy these into your project
  0-foundation/           One-time setup: AGENTS.md, policy, tiers, DoD
  1-discover/             Problem brief, research synthesis
  2-define/               PRD, feature spec
  3-design/               Technical design, ADR, threat model
  4-plan/                 Task breakdown, agent task card
  5-build/                Session brief, prompt library
  6-verify/               Test plan, eval plan, PR template, review checklist
  7-release/              Release plan, release notes
  8-operate-learn/        Runbook, postmortem, retro, metrics scorecard
```

## Recommended layout in your product repo

```
AGENTS.md                         # Agent context (symlink CLAUDE.md -> AGENTS.md if using Claude Code)
docs/
  product/<feature>/prd.md
  specs/<feature>/spec.md         # Source of truth for behavior
  design/<feature>/design.md
  adr/NNNN-title.md
  plans/<feature>/tasks.md
  runbooks/<service>.md
  postmortems/YYYY-MM-DD-title.md
.github/pull_request_template.md
evals/                            # Only if you ship AI features
```

Keep specs and decisions **in the repo**, next to the code. Agents can read
what's in the repo; they can't read your Confluence page from 2023.

## How to start

1. Read [Principles](playbook/principles.md) (15 min). Agree on risk tiers
   and autonomy levels with your team. This matters more than anything else.
2. Do the [Foundation](playbook/0-foundation.md) setup on one repo.
3. Run one real feature through the full cycle using the templates.
4. Hold the retro, prune what didn't help, then expand. See [Adoption](playbook/adoption.md).
