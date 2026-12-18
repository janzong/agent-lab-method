# Run Contract and Validity

## Problem

An archive viewer can appear healthy while silently dropping malformed runs,
turning unavailable measurements into zero, or combining artifacts from
different executions.

## Minimum Contract

Keep these concerns distinct:

| Concern | Minimum fields |
|---|---|
| Identity | run ID, project, mode, schema version |
| Outcome | start and finish times, success/failure, error code |
| Measurements | calls, tokens, cost, steps, duration, or explicit unknown |
| Evidence | source artifact path and digest, normalized artifact path |
| Provenance | code revision, runner identity, scenario and model identity |

The implementation in this package freezes normalized records and preserves
unknown metrics as `None`. It rejects inconsistent delayed-mastery records
instead of presenting them as valid measurements.

## Fail-Closed Checks

Apply these checks before a record becomes eligible for comparison:

```text
identity and schema version are present
counts are non-negative integers
correct <= answered <= assigned
denominator is not zero
probe or entity keys are unique
enum values belong to the declared vocabulary
window and session indices are valid
source and probe hashes are frozen
required integrity gates are explicitly true
```

A missing artifact and an invalid artifact are different outcomes. Both may be
rejected, but only the latter indicates malformed evidence.

## Evidence To Retain

- source and normalized artifact hashes;
- record count and rejected count with rejection reasons;
- each failed gate;
- the code revision and schema version used for normalization;
- whether the result came from synthetic, replay, or live data.

## Boundary

These checks establish structural coherence and evidence identity. They do not
establish semantic correctness, task quality, or learning effectiveness.
Stricter adapters may add application-specific success criteria; that does not
mean every consumer should silently copy those criteria.

## Review Question

Can a reviewer distinguish an absent measurement, an invalid record, a valid
failed task, and a successful task from the retained artifact alone?
