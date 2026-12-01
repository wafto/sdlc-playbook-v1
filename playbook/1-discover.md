# Phase 1 — Discover

**Goal:** Decide whether a problem is worth solving and how much to bet on it,
*before* anything gets specified.

AI makes building so cheap that the main risk moves from "can we build it?" to
"should we build it?" Discovery is the defense against efficiently building the
wrong thing.

## Entry gate
- A signal exists: customer feedback, metric movement, incident trend, strategic goal, or tech debt pain.

## Exit gate
- [ ] Problem brief approved by the product owner (and tech lead for technical initiatives)
- [ ] Evidence is cited, not asserted
- [ ] Appetite set (how much time and effort the problem is worth)
- [ ] Decision recorded: **pursue / park / kill**

## Steps

| Step | Human | AI |
|------|-------|----|
| 1. Frame the problem | Writes the first framing: who, what pain, why now | Challenges the framing: alternative problem statements, hidden assumptions |
| 2. Gather evidence | Chooses sources, talks to users | Synthesizes tickets, interviews, analytics, and competitor docs; clusters themes; quantifies |
| 3. Explore the solution space | Picks directions worth testing | Generates options, including "do nothing" and "buy, not build"; builds throwaway prototypes |
| 4. Prototype (optional) | Runs the prototype with users | Builds disposable prototypes in hours, not weeks |
| 5. Size the bet | Sets appetite, decides | Estimates rough cost and risk using the codebase as context |

## AI-native practices

- **Disposable prototypes are cheap, so use them.** Show users clickable
  prototypes instead of debating mockups. Label them disposable and **never
  promote prototype code to production**. Rebuild from the spec.
- **Synthesis with receipts.** When AI summarizes research, require citations
  back to source quotes or tickets. Uncited synthesis amplifies the
  model's priors, not your users' voices.
- **Red-team the problem.** Ask an agent to argue the problem *isn't* worth
  solving. If its case is strong, listen.

## Anti-patterns
- Skipping discovery because "we can just build it and see." Building is cheap.
  Maintaining, supporting, and removing are not.
- Treating AI-generated personas or synthetic users as evidence. They help
  generate hypotheses; they aren't data.

## Templates
- [Problem brief](../templates/1-discover/problem-brief.md)
- [Research synthesis](../templates/1-discover/research-synthesis.md)
