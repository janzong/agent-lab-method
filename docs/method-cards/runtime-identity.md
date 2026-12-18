# Runtime Identity

## Problem

A health endpoint can return success while the serving process runs old code,
the frontend artifact differs from the reviewed build, the selected model is
not the model actually served, or an experiment records output without a
stable connection to its source revision.

## Method

Bind an observation to the runtime before making a claim about it:

| Identity | Check |
|---|---|
| Code | target commit equals the commit reported by the service |
| Process | service start time is after the intended build and restart |
| Frontend or bundle | served artifact digest equals the reviewed digest |
| Data or model artifact | expected digest equals the digest used for the run |
| Provider and model | requested provider/model equals the served metadata |
| Scenario and runner | frozen names, versions, and bundle hashes match the protocol |
| Replica parity | required files, table counts, or checksums match within the declared tolerance |

The deploy or experiment manifest should record both target and observed
identity. A mismatch blocks attribution of results to the intended revision,
even when health checks pass.

## Evidence To Retain

- target and observed commit;
- process start time;
- health response containing a version and commit;
- frontend and runner artifact hashes;
- requested and served model and provider;
- relevant data counts or checksums;
- rollback revision;
- verification command and result.

## Boundary

Runtime identity proves which software, artifact, and configuration produced an
observation. It does not prove semantic correctness, output quality, or that a
result generalizes beyond the measured task.

## Review Question

Can an outsider identify exactly which code, artifacts, data, and model produced
this result without relying on a local deployment note or the operator's
memory?
