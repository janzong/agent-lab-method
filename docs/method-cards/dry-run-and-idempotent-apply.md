# Dry-run and Idempotent Apply

## Problem

Batch maintenance can rewrite production state before its effect is understood.
A retry after partial failure can then duplicate, skip, or reverse changes
without leaving a reliable account of what happened.

## Method

Make the safe path the default:

```text
default command: read-only plan
explicit command: --apply --yes
```

The plan should report:

- input rows read;
- actions planned, grouped by action type;
- rows skipped and why;
- rows rejected and why;
- expected writes;
- manifest and rollback location.

An apply run should:

1. validate the input and plan before writing;
2. preserve the pre-change state or a tested rollback point;
3. execute only the approved action set;
4. report actual writes and resulting state;
5. treat the same decision on the same object as a no-op;
6. preserve historical decisions rather than overwriting them.

Downstream readers must exclude retired, merged, or otherwise inactive objects
according to the declared state model.

## Evidence To Retain

- command and explicit approval;
- input and plan artifact hashes;
- planned and actual mutation counts;
- skipped and rejected reasons;
- manifest and rollback path;
- integrity check and post-apply readback;
- a repeated-apply result proving idempotence.

## Boundary

A dry run proves the behavior of the planner on that input. It does not prove
transactional safety under concurrent writers. An idempotent apply does not
make an incorrect decision reversible or correct; it only makes replaying that
decision safe.

## Review Question

If the apply process is interrupted, can an operator identify the previous
state, the intended change, and a safe replay path without guessing?
