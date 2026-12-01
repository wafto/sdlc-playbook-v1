# Phase 3 — Design

**Goal:** Decide *how* the system will satisfy the spec, record decisions that
are expensive to reverse, and give agents a structure to build within.

Without a design, agents make architecture decisions implicitly, one task at a
time, and every task makes a slightly different one. Design is how you keep a
coherent system when many agent sessions touch it.

## When is a design doc needed?

| Situation | Needed? |
|-----------|---------|
| Change follows an existing pattern in one module (T0–T2) | No. The spec + task card is enough. |
| Change follows an existing pattern in one module (T3+) | Yes, but a short design note is enough |
| New module, service, data model, or integration | Yes, a technical design |
| Choice between real alternatives with lasting consequences | Yes, an ADR |
| Touches auth, PII, payments, external input, or permissions (T3+) | Yes, a threat model |

## Entry gate
- Approved spec

## Exit gate
- [ ] Design reviewed by the tech lead (and a security reviewer for T3+)
- [ ] Significant decisions captured as ADRs
- [ ] Interfaces and contracts (API schemas, events, DB schema) defined concretely
- [ ] Testing strategy agreed at design level
- [ ] Rollout and migration approach known

## Steps

| Step | Human | AI |
|------|-------|----|
| 1. Map current state | Validates the map | Explores the codebase: relevant modules, patterns in use, similar past features, constraints |
| 2. Generate options | Picks 2–3 serious options | Proposes options with tradeoffs; builds spikes to test risky assumptions |
| 3. Decide | **Makes the call**, writes the ADR rationale | Drafts the ADR, steelmans the rejected option |
| 4. Detail contracts | Reviews | Drafts schemas, interfaces, sequence diagrams (Mermaid), migration steps |
| 5. Threat model (T3+) | Security reviews | STRIDE pass over data flows, proposes mitigations |
| 6. Design review | Team reviews | Pre-review: checks the design against the spec for uncovered requirements |

## AI-native practices

- **Contracts first.** Commit interface definitions (OpenAPI, protobuf, TS
  types, DB migrations) before implementation tasks start. They become the
  shared truth across parallel agent sessions and stop drift.
- **Spikes are cheap.** When an option hinges on an unknown ("can the library
  handle X?"), have an agent build a 1-hour spike instead of debating. Throw
  the spike away.
- **ADRs are context.** Agents that read `docs/adr/` stop proposing the option
  you already rejected. Reference relevant ADRs in task cards.
- **Diagrams as code.** Use Mermaid in markdown so agents can read and update them.

## Anti-patterns
- Letting the first agent session's implementation *become* the design.
- Design docs that restate the spec instead of making decisions.
- ADRs that record the decision but not the *why*. The why is what stops
  future relitigating, by humans and agents alike.

## Templates
- [Technical design](../templates/3-design/technical-design.md)
- [ADR](../templates/3-design/adr.md)
- [Threat model](../templates/3-design/threat-model.md)
