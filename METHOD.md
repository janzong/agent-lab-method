# Method Notes

## Scope

This package is a small, public slice of methods used to observe agent systems.
It normalizes synthetic GenMentor archive artifacts into a read-only `Run`
contract and runs without network access.

The run contract is implemented here. The change-control and experiment
disciplines below are documented as portable method cards; they are not
runtime features of this package.

## Method Map

| Layer | Question it answers | Evidence artifact |
|---|---|---|
| Run contract | What happened, and can the record be inspected without changing it? | Normalized `Run`, source artifact hashes, explicit parse errors |
| Validity gates | Is the observed data internally consistent and eligible for comparison? | Count checks, integrity flags, frozen probe and source hashes |
| Change discipline | Can a production change be previewed, replayed, and attributed to the right runtime? | Dry-run manifest, idempotent apply result, runtime identity |
| Experiment discipline | Does the result support the claim being made, at what cost? | Frozen protocol, all attempts retained, allowed and excluded conclusions |

The first two layers are demonstrated by the code and tests. The last two are
method cards grounded in production and experiment records outside this
minimal package. An implemented mechanism is not automatically a measured one;
advancing that status requires a named metric and a reproducible check.

## Invariants

- source artifacts are read-only, and normalization writes elsewhere;
- malformed archives raise explicit parse errors rather than being skipped;
- unavailable metrics stay unknown; they are not silently encoded as zero;
- `correct <= answered <= assigned`, probe IDs are unique, and vocabularies are
  closed;
- delayed-mastery results require unchanged archives, a passed leak scan,
  recomputable scoring, and verified window timestamps;
- no prompt, response, credential, or private run is included;
- synthetic fixtures are the only data shipped here.

## Portable Cards

- [Run contract and validity](docs/method-cards/run-contract-and-validity.md):
  separate missing from invalid, fail closed on inconsistencies, and retain
  evidence identity.
- [Dry-run and idempotent apply](docs/method-cards/dry-run-and-idempotent-apply.md):
  preview every mutation, require explicit apply approval, and make replay safe.
- [Runtime identity](docs/method-cards/runtime-identity.md): do not attribute
  output to a commit, artifact, or model until the running identity is proven.

## Transfer Boundaries

- Synthetic fixtures validate parsing and contracts only; they do not measure
  learning, coverage, model quality, or user value.
- A valid run is not necessarily a successful task. Preserve legitimate task
  failures in quality and cost counts.
- Passing structural or evidence gates does not prove semantic correctness.
- A result from one task does not automatically transfer to another task or
  system. In Concordia v0.15 Stage R, both the 2-agent and 4-agent groups
  completed one of three runs, while the observed 4-agent cost was 2.115 times
  higher. That evidence does not support a default 4-agent configuration for
  that task; it does not establish a general ranking of agent counts.
