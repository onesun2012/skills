---
name: design-forensics
description: Use when debugging unresolved, intermittent, production-only, non-reproducible, distributed-system, auth/session, concurrency, cache, data-corruption, identity-mismatch, or heisenbug issues where guessing root causes would be unsafe.
---

# Design Forensics

## Overview

Use evidence-first debugging for "mystery" failures. Do not guess the root cause first; design the smallest probes that can distinguish competing explanations, collect evidence, then fix only what the evidence supports.

This skill is for ambiguous failures where normal reproduction and stack-trace debugging are not enough.

## When Not To Use

- Do not use the full workflow for a small local failure with a clear stack trace and stable reproduction.
- Do not delay an obvious rollback, mitigation, or security containment step while building a probe plan.
- Do not add production instrumentation when existing logs, tests, traces, or database state already prove the root cause.
- Do not use this as a general debugging checklist for every bug. Use it when guessing would create material risk.

## Required Output

Before proposing a fix, produce this structure:

```text
Facts:
Evidence:
Inferences:
Guesses:
Invariants:
Hypotheses:
Evidence Matrix:
Probe Plan:
Safety Constraints:
Decision Rules:
Fix Gate:
Cleanup and Verification:
```

If a section has no content yet, write `Unknown` and name the probe or source needed to fill it. Do not merge guesses into evidence.

## Workflow

1. Freeze the current facts.
   - List observed symptoms, timestamps, affected users, affected systems, and known non-events.
   - Mark each item as evidence, inference, or guess.
   - Stop any fix proposal that depends on an untested guess.

2. State the invariants.
   - Identity: which user, tenant, session, token, request, or account must remain stable?
   - Data: which uniqueness, ownership, lifecycle, ordering, or idempotency rule must hold?
   - Boundary: where does state cross processes, caches, queues, responses, tabs, or services?
   - Time: which await, retry, race, cache TTL, or deployment window could separate cause from symptom?

3. Build an evidence matrix before editing production logic.

| Hypothesis | Probe | Confirms | Refutes | Next action |
| --- | --- | --- | --- | --- |
| Response identity changes after auth | Log request user and response credential fingerprint at send time | Mismatch appears in same request id | Request and response identity always match | Inspect shared response/header/session mutation |
| Stale cache returns another user's data | Log cache key, owner id, value owner id, and hit/miss | Cache key owner differs from value owner | Owner matches on all hits | Inspect cache key composition and invalidation |
| Historical data pollution remains after fix | Query duplicate or cross-owner records | Invalid rows exist | No invalid rows | Write cleanup migration and add constraints |

4. Design safe probes.
   - Prefer request ids, hashed fingerprints, counts, and stable internal ids.
   - Do not log secrets, raw tokens, session cookies, passwords, private content, or PII unless explicitly approved and minimized.
   - Add sampling, TTL, redaction, and a rollback path for production instrumentation.
   - Put probes at boundaries: input, ownership decision, mutation, cache read/write, queue publish/consume, response send, client state change.

5. Define decision rules before collecting data.
   - For every probe, write "if this appears, it means X; if absent after N events, rule out Y."
   - Include the minimum sample size, time window, and affected cohort needed to trust the signal.
   - Avoid probes that only create more interesting logs without discriminating hypotheses.

6. Collect evidence and narrow.
   - Compare evidence against the matrix.
   - Update confidence levels.
   - Remove disproven branches.
   - Add a new probe only when the existing evidence cannot distinguish the remaining hypotheses.

7. Fix the proven fault.
   - Keep the fix scoped to the evidence.
   - Add regression tests that encode the violated invariant.
   - For concurrency, session, cache, and distributed-state bugs, test the interleaving or boundary condition, not just the happy path.

8. Clean residual damage.
   - Search for corrupted rows, duplicate bindings, wrong ownership, bad cache entries, stuck jobs, and derived data that outlived the bug.
   - Add constraints, uniqueness checks, backfills, cleanup scripts, or monitors where needed.

9. Close with proof.
   - Show the before/after evidence.
   - Verify tests, migrations, monitors, and cleanup.
   - Name any residual risk or remaining unknown.

## Production Safety

- Default to read-only evidence first: existing logs, traces, metrics, database queries, and reproducible tests.
- Keep new probes minimal, reversible, and easy to remove.
- Do not transmit logs or user data to external services unless the user explicitly requests that destination.
- Redact or hash sensitive fields before storage. Prefer stable fingerprints over raw values.
- Attach TTL or cleanup instructions to temporary logs, flags, dashboards, and diagnostic tables.
- Treat production changes as gated: state the rollback path, expected overhead, and blast radius before deployment.

## Quick Reference

| Situation | Use this move |
| --- | --- |
| Too many plausible root causes | Evidence matrix |
| Bug only happens in production | Minimal safe probes |
| Identity, tenant, or account mismatch | Boundary fingerprints at request, state mutation, and response |
| Cache or queue suspected | Log key, owner, payload owner, hit/miss, publish/consume ids |
| Race or async interleaving suspected | Probe before and after awaits, shared mutable containers, retries, and callbacks |
| Fix may leave bad history | Cleanup audit plus constraint |
| Team wants to patch immediately | Ask which invariant the patch proves and which evidence supports it |

## Example Probe Plan

For a suspected auth/session mix-up:

```text
Invariant:
  A response must never carry credentials for a different user than the request owner.

Probe:
  At request start: request_id, hashed_session_id, user_id.
  At auth mutation: request_id, user_id, credential_fingerprint.
  At response send: request_id, user_id, credential_fingerprint.

Decision:
  If response credential_fingerprint differs from the request user's expected fingerprint,
  inspect shared response/header/session mutation and async interleavings.
  If all fingerprints match across affected events, move to client storage, cache, or database ownership probes.
```

## Common Mistakes

| Mistake | Correction |
| --- | --- |
| Proposing a fix before the evidence matrix | Write the matrix first, then decide the smallest probe |
| Logging everything | Log only fields that discriminate hypotheses |
| Logging secrets to make debugging easier | Use hashes, internal ids, redaction, and short retention |
| Treating "cannot reproduce" as "cannot test" | Test invariants, interleavings, and boundary contracts |
| Stopping after the acute fix | Audit historical pollution and add constraints or monitors |
| Adding broad refactors during the investigation | Keep investigation probes and proven fixes small |
| Calling a guess an inference | Name the evidence that supports it, or keep it in Guesses |
| Keeping temporary probes forever | Remove them or convert them into intentional monitors with ownership |

## Completion Criteria

Finish only when:

- The root cause is supported by collected evidence, not just plausibility.
- The violated invariant is captured in tests or monitors.
- Production probes are removed, reduced, or intentionally retained with safe retention.
- Residual corrupted data has been audited and cleaned or explicitly documented.
- The final report separates evidence, inference, fix, verification, and remaining risk.
