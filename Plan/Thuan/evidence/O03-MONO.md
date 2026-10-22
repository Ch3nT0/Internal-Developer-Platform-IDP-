# O03-MONO — failure-path evidence in progress

**Date:** 2026-10-21–22. **Status:** Doing; full matrix awaits a healthy M04 baseline.

| Case | Expected | Observed | Result |
| --- | --- | --- | --- |
| Permission policy missing `fetch:template` | Task fails without publishing | Task `3eee42c8-07cf-4a4d-9bfd-65c0cd4b9989` failed at render, before repo creation | Pass for fail-closed behavior; policy fixed and same task retried successfully |
| New task using reserved app name | No duplicate/overwrite | Task `293c74ac-aec0-4cda-b11e-f68b9092e406` rejected at reservation; original task later completed | Pass |
| CI build failure | No deploy of failed image | Run `39580870611` failed at Buildx cache export; deploy job skipped, no image tag or VPS container exists | Pass for fail-closed behavior; success rerun pending PR #1 review |
| Secret leakage in generated repository | No credential values | Git tree had 12 app files; exact-value scan against sensitive backend values found zero matches | Pass for generated repo; full log scan pending |
| Python first deploy health mismatch | Fail until reported SHA matches; do not report false success | Run `39711983247` attempt 1 failed after image pull because `/version` JSON contained whitespace; fixed host parser and reran the failed job as attempt 2, which passed; host source SHA and digest matched | Pass for fail-closed verification and recovery; live rollback still pending |
| Python generated repo secret scan | No backend credential values in source | Scanned all 12 blobs on `mono-python-1022a/main` against configured secret values and credential signatures; zero matches | Pass for generated repo; CI/deploy log scan remains pending |

The Backstage task and GitHub runs contain no credential value in the evidence recorded here. This is not a completed O03 matrix: wrong owner/direct request, expired central credential, secret API failure, invalid Docker Hub token, SSH unreachable, host-key mismatch and failed-health rollback require controlled live fixtures after M04 has a healthy release. Local unit/fixture tests cover several of those paths but do not replace host acceptance.
