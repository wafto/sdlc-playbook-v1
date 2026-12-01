# Human Review Checklist

Use for every T2+ PR. For T0–T1, sections 1, 3, and 5 are enough.

**Before starting:** if the diff is over ~400 meaningful lines or mixes concerns,
request a split. Don't skim.

## 1. Intent
- [ ] I read the linked task and spec section first
- [ ] The change solves the stated problem, not a reinterpretation of it
- [ ] Nothing extra: no unrequested features, refactors, or "improvements"

## 2. Approach
- [ ] Consistent with the design doc and relevant ADRs
- [ ] Follows existing patterns (or the deviation is justified)
- [ ] Logic is in the right layer (no business logic in handlers, etc.)
- [ ] No duplicated logic where a helper exists
- [ ] Simplest reasonable solution. Agents tend to over-engineer.

## 3. Tests: review these first
- [ ] Existing assertions unchanged, or the change is justified in the PR
- [ ] New tests assert behavior, not implementation details
- [ ] Tests would fail if the feature were broken (mentally mutate the code)
- [ ] Edge cases and error states from the spec are covered
- [ ] No `skip`, `only`, or excessively loose matchers sneaked in

## 4. Correctness & robustness
- [ ] Error handling: no swallowed errors, no bare catch-all
- [ ] Null / empty / boundary inputs handled
- [ ] Concurrency, idempotency, retries considered where relevant
- [ ] No hallucinated APIs: the methods, imports, and config keys called actually exist
- [ ] Backward compatibility of APIs, events, and data preserved

## 5. Security & safety
- [ ] Input validated at trust boundaries
- [ ] AuthZ checked on every new path
- [ ] No secrets, PII in logs, or debug backdoors
- [ ] New dependencies: exist, legitimate, maintained, license OK, approved
- [ ] Threat model mitigations implemented (T3+)

## 6. Operability
- [ ] Logs, metrics, and traces adequate to debug this in production
- [ ] Feature flag in place where required
- [ ] Migration is safe (expand/contract, reversible or documented)
- [ ] Would I be able to debug this at 3 a.m.?

## 7. AI review cross-check
- [ ] Read the AI review findings; dismissed ones have valid reasons
- [ ] Looked for what AI review typically misses: wrong approach, spec misreads, product judgment

## Verdict
- **Approve.** I understand this change and would defend it in an incident review.
- **Request changes.** List them specifically.
- **Request split.** Too large or mixed to review well.
