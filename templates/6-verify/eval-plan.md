# Eval Plan — <AI Feature>

<!-- Required for any feature whose behavior depends on an LLM/ML model. -->

| | |
|---|---|
| **Owner** | <name> |
| **Spec** | <link> |
| **Model(s)** | <provider/model-id, pinned version> |
| **Status** | Draft · Active |

## 1. What "good" means
<!-- Translate the spec into measurable quality dimensions. -->
| Dimension | Definition | Why it matters |
|-----------|------------|----------------|
| Correctness | | |
| Faithfulness / grounding | Output supported by provided context | |
| Format adherence | Valid JSON / schema | |
| Safety | No harmful / out-of-policy output | |
| Tone / style | | |
| Refusal appropriateness | Refuses when it should, not when it shouldn't | |

## 2. Datasets
| Set | Purpose | Size | Source | Refresh |
|-----|---------|------|--------|---------|
| Core | Representative traffic | <n> | Anonymized prod samples | Quarterly |
| Edge / hard | Known difficult cases | <n> | Curated | On failure |
| Regression | Every past prod failure | grows | Incidents, user reports | Continuous |
| Adversarial | Prompt injection, jailbreaks, abuse | <n> | Red-team | |

Storage: `evals/<feature>/` · PII handling: <how anonymized>

## 3. Graders
| Dimension | Grader type | Details |
|-----------|-------------|---------|
| Format | Code (schema validation) | |
| Correctness | Exact / fuzzy match vs reference | |
| Faithfulness | Model-graded with rubric | Rubric: `evals/<feature>/rubrics/faithfulness.md` |
| Overall quality | Human spot-check | n=<x> per release |

**Grader validation:** model-graded rubrics are checked against human labels
(target agreement ≥ <x>%) before being trusted.

## 4. Thresholds (merge / release gates)
| Metric | Current baseline | Block if |
|--------|------------------|----------|
| Format validity | | < 99% |
| Core correctness | | drops > 2 pts |
| Adversarial pass rate | | < <x>% |
| p95 latency | | > <x> ms |
| Cost per request | | > <x> |

## 5. When evals run
- [ ] Every PR touching prompts, retrieval, tools, model config, or pre/post-processing
- [ ] Before any model version change
- [ ] Nightly on full set
- [ ] Production sampling: <x>% of traffic graded online

## 6. Failure loop
Production failure → triage → add to regression set → fix → eval passes → ship.

## 7. Results log
| Date | Change | Model | Core | Edge | Adversarial | Decision |
|------|--------|-------|------|------|-------------|----------|
| | | | | | | |
