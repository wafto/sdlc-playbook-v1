# Risk Tiers & Autonomy — <Project>

Assign a tier to every task at planning time. When a task matches several rows,
**the highest tier wins**.

## Tier rubric

| Tier | Criteria (any one qualifies) |
|------|------------------------------|
| **T4 Critical** | Security controls, authn/authz core, cryptography, compliance logic, irreversible data operations, anything that could cause legal/regulatory exposure |
| **T3 High** | Payments/billing, PII handling, schema migrations on large/critical tables, public API contract changes, infrastructure/IaC, permissions changes, cross-service contracts |
| **T2 Medium** | New user-facing features following established patterns, internal API additions, non-critical data model changes, performance-sensitive paths |
| **T1 Low** | Isolated UI changes, internal tools, test additions, refactors in well-covered code, dependency patch bumps |
| **T0 Trivial** | Docs, comments, copy, dev tooling config, typo fixes |

## Path mapping
<!-- Map your codebase so tiering is fast and consistent. Mirror critical paths in CODEOWNERS. -->
| Path / domain | Minimum tier | Code owner |
|---------------|--------------|------------|
| `src/auth/**` | T4 | @<security-team> |
| `src/billing/**` | T3 | @<payments-team> |
| `migrations/**` | T3 | @<data-owner> |
| `infra/**` | T3 | @<platform-team> |
| `src/api/public/**` | T3 | @<api-owner> |
| `src/features/**` | T2 | — |
| `src/admin/**` | T1 | — |
| `docs/**` | T0 | — |

## Requirements by tier

| | T0 | T1 | T2 | T3 | T4 |
|---|---|---|---|---|---|
| **Spec required** | No | Issue/card | Yes | Yes | Yes |
| **Design doc** | No | No | If new pattern | Yes (a short note if it follows an existing pattern) | Yes |
| **Threat model** | No | No | If external input | Yes | Yes |
| **Max autonomy** | L3 (L4 auto-merge w/ green CI) | L3 (human merges) | L2 | L1 | L0–L1 |
| **Tests-first (separate task)** | No | No | Required | Required | Required |
| **AI review** | Optional | Yes | Yes | Yes | Yes |
| **Human reviewers** | 0–1 | 1 | 1 (full checklist) | 2 incl. code owner | Code owner + security |
| **Feature flag** | No | Optional | Yes | Yes | Yes |
| **Rollout** | Continuous | Continuous | Staged | Staged + metric gates | Staged + go/no-go |
| **Rollback plan** | Revert | Revert | Flag off | Documented + tested | Documented + rehearsed |

## Autonomy cap by verification strength
Lower the autonomy level if the touched area has:
- Changed-line coverage < 70% → max L2
- No integration tests for the flow → max L2
- Known flaky tests in the area → max L1 until fixed
- No typecheck or weak types (`any`-heavy) → max L2
