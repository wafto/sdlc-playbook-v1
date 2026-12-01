# AI Usage Policy — <Team / Org>

| | |
|---|---|
| **Owner** | <name, role> |
| **Approved by** | <engineering lead, security, legal> |
| **Effective** | <YYYY-MM-DD> |
| **Review cadence** | Quarterly |

## 1. Purpose
Enable the team to use AI tools for software development productively while
protecting customer data, IP, security, and quality.

## 2. Approved tools & models
| Tool | Approved uses | Data allowed | Notes |
|------|---------------|--------------|-------|
| <e.g. Claude Code (enterprise)> | All SDLC phases | Source code, internal docs | Zero data retention / no training on our data |
| <IDE assistant> | Code completion | Source code | |
| <Chat assistant> | Research, drafting | Public + internal (non-confidential) | No customer data |

Using unapproved tools with company code or data is not permitted. To request
a new tool, contact <owner/channel>.

## 3. Data classification rules
| Data class | Can go into prompts/context? |
|------------|------------------------------|
| Public | Yes |
| Internal (code, docs, designs) | Yes, approved tools only |
| Confidential (strategy, financials, unreleased plans) | Approved tools only, minimum necessary |
| Customer data / PII | **No.** Use synthetic or anonymized data. |
| Regulated (PHI, PCI, etc.) | **Never** |
| Secrets & credentials | **Never** |

## 4. Accountability
- The engineer who opens a PR is accountable for its contents, regardless of how they were produced.
- You must be able to explain any code you submit.
- AI agents do not approve PRs or execute production changes.

## 5. Required practices
- Follow risk tiers and autonomy levels (see `risk-tiers.md`)
- Disclose significant AI involvement in PRs (template checkbox)
- New dependencies proposed by AI must be verified to exist and be legitimate, and must be approved in review
- Agents run sandboxed with no production credentials
- Report suspected data leakage or prompt-injection incidents to <security channel> immediately

## 6. Prohibited
- Pasting secrets, customer data, or regulated data into any AI tool
- Using AI output to bypass code review or security controls
- Disabling agent safety settings (sandbox, permission prompts) on machines with production access
- Submitting AI-generated code you have not read

## 7. AI in the product (if applicable)
Product features using LLMs additionally require: model inventory entry, eval
plan, pinned model versions, kill switch, PII handling review, and
user-facing disclosure where required.

## 8. Exceptions
Request via <process>. Exceptions are time-boxed and recorded.
