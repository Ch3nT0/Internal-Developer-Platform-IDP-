# O03-MONO — failure-path evidence in progress

**Date:** 2026-10-21–23. **Status:** Doing; a healthy Python baseline now exists,
and host failure paths have been exercised without changing that app.

| Case | Expected | Observed | Result |
| --- | --- | --- | --- |
| Permission policy missing `fetch:template` | Task fails without publishing | Task `3eee42c8-07cf-4a4d-9bfd-65c0cd4b9989` failed at render, before repo creation | Pass for fail-closed behavior; policy fixed and same task retried successfully |
| New task using reserved app name | No duplicate/overwrite | Task `293c74ac-aec0-4cda-b11e-f68b9092e406` rejected at reservation; original task later completed | Pass |
| CI build failure | No deploy of failed image | Run `39580870611` failed at Buildx cache export; deploy job skipped, no image tag or VPS container exists | Pass for fail-closed behavior; success rerun pending PR #1 review |
| Isolated build-stage failure after passing tests | Failed build does not publish a tag or replace the healthy release | Temporary Python branch at `9df7a82581a4` dispatched run `39887913011`: test success, build failure on missing Dockerfile, deploy skipped. Fixture SHA tag returned 404; production container ID, digest, start time and health were unchanged. The branch was deleted after verification | Pass |
| Secret leakage in generated repository | No credential values | Git tree had 12 app files; exact-value scan against sensitive backend values found zero matches | Pass for generated repo; selected log archives scanned below |
| Python first deploy health mismatch | Fail until reported SHA matches; do not report false success | Run `39711983247` attempt 1 failed after image pull because `/version` JSON contained whitespace; fixed host parser and reran the failed job as attempt 2, which passed; host source SHA and digest matched | Pass for fail-closed verification and recovery; live rollback still pending |
| Python generated repo secret scan | No backend credential values in source | Scanned all 12 blobs on `mono-python-1022a/main` against configured secret values and credential signatures; zero matches | Pass; CI/deploy log scan recorded below |
| Wrong Catalog owner through direct Monolithic task | Stop before reservation/publish | Task `346e18a1-641d-4851-8684-ceb744a4f899` used `group:default/forged`; `app-target` failed with owner-membership error, render/publish/provision/register were skipped, GitHub repo remained 404 and registry had no fixture app | Pass |
| Unrelated user resubmits an existing Monolithic app | Reject before publish/deploy; keep running release | Signed-in `k05-user-b` submitted direct task `64a4b15e-8114-4c8c-949b-0a0ff71b767e` for `mono-python-1022a`. Task failed at `app-target` with `belongs to another application request`; render, publish, provision and register did not complete. Admin's live Docker status before/after remained `running/healthy` with identical source SHA, image ID, digest and start time | Pass |
| Digest pull failure on live host fixture | Old healthy container remains untouched | `mono-o03-fixture` was deployed with the known Python digest/SHA. A second deploy using a nonexistent digest and new SHA exited 1 with `Image pull failed`; Docker container ID and baseline SHA were unchanged, status remained `running/healthy` | Pass |
| Invalid Docker Hub credential in isolated login and live Actions | Reject before any image push/deploy | Isolated `docker login` exited 1. In Python workflow run `39740232391`, a temporary invalid repository token caused `test:success`, `build:failure`, `deploy:skipped`; the production container was unchanged. The valid token was restored and recovery run `39740936454` passed all jobs. Both log archives were scanned with zero secret matches | Pass |
| New image fails version/health on live host fixture | Roll back old image and recheck health | A second deploy used the known image digest with deliberately wrong expected SHA. New container could not pass `/version`; deploy exited 1 and reported `Rollback healthy`. Old image ID and source SHA were restored, status `running/healthy` | Pass |
| SSH host unreachable / pinned host key mismatch | Fail before remote execution | Closed port and a wrong temporary known-hosts key each returned SSH exit 255; host-key verification was rejected. The fixture remained healthy | Pass |
| Credential leakage across logs and PR source | Zero configured secret values/key signatures | Scanned 5 Actions run archives (including failed credential test and recovery), 106 Scaffolder events from the two successful app tasks, Docker logs from fixture/Python app, and all 12 blobs at each Python/Node PR head. Zero matches. The wrong-owner task events were also scanned with zero matches | Pass for these artifacts |
| Same source SHA, changed Docker digest on rerun | Host must run the digest selected by CI | Recovery run `39740936454` republished the existing SHA tag with digest `sha256:c2dba7446715a6b3c2b3c07e8c2e0d9fd255c8fdac4b6e4e58d27d0438e35c22`; the old helper returned `Already healthy` while the host still ran `sha256:1b0468667e1ebbbf908614269e1153e85dbd4f21198833df1523a99bbf4ca25d`. The helper now requires SHA and digest to match. An isolated same-SHA/new-digest fixture replaced the container, then an exact repeat kept it. The production Python container was reconciled to the new digest and remains healthy | Fixed and verified on host |
| Limited GitHub token on Secrets API | Deny a token without Secrets permission; central credential remains usable | Existing O03 limited token read `.template-root` on its selected repo `k05-rbac-1019a` (HTTP 200), but GitHub returned 403 for both `actions/secrets/public-key` and `actions/secrets`. The central credential returned HTTP 200 for the Monolithic Python repo marker, public key and four secret names. No secret values or API response bodies were read. The limited token is scoped to the K05 repo and returns 404 for the Python repo | Partial: real API authorization boundary; no Monolithic Scaffolder failure/retry yet |
| Controlled Monolithic secret API failure/retry | Provision step fails clearly, leaks no token, retry targets the same repo/task, production state is unchanged | Opt-in acceptance test ran the real `portal:github:provision-monolithic-delivery` action twice for task `53598f67-72aa-4552-a951-a63559504f05` and repo `mono-python-1022a`. Real central API reads first validated the repo ID, owner, task marker and workflow. The existing limited token then received HTTP 404 at `actions/secrets/public-key` because it is scoped to another repo; the action reported `phase=get-public-key`, repository and safe retry guidance without either token. The retry used the central token for the real public-key, secret-name and variable-name reads. All writes, Docker Hub changes and workflow dispatch were local no-ops; existing four secret and three variable names satisfied confirmation. Test passed 1/1 in 1.99 s. At `2026-10-23T03:35:33+02:00`, the live container remained `running/healthy`, digest `sha256:c2dba744...e35c22`, and `/version` remained `b081bf1c...c14948` | Pass for live read-only failure/retry acceptance; does not claim a live Scaffolder task retry or secret rewrite |

The live host fixture used a separate root-owned allocation on loopback port
18082 and the public Python image; it never replaced the running Python app.
After the tests, its container and allocation were removed. The real app
`mono-python-1022a` still returned HTTP healthy and the original SHA at
`/version`. Focused central-publish and Monolithic-provision tests passed
35/35, covering missing/401/403 central credential handling, secret/variable
failure and safe retry without printing raw upstream responses.

The generated workflow now reuses the published source-SHA digest when that
public Docker Hub tag already exists, avoiding tag overwrite on a routine
rerun. The latest reviewed workflow heads are in protected Python PR #1
(`7271f822e262`) and Node PR #1 (`9280752ea6b0`); their PR runs
`39886727979` and `39886729279` passed the test job and skipped build/deploy
as intended. Their `main` branches still need reviewer approval before this
workflow change applies to normal releases.

The controlled acceptance is implemented in
`packages/backend/src/scaffolderMonolithicSecrets.live.test.ts`. It is opt-in,
requires both credentials at runtime, and cannot perform mutations. Ordinary
focused tests passed 8/8 with the live case skipped; opt-in live mode passed
1/1. This closes the safe API-level Monolithic failure/retry case available
under the current token scopes.

This is not a completed O03 matrix. The central credential was not replaced in
the live Backstage instance, because that would affect every publish/provision
request and require handling the real secret values. The limited token cannot
run the live task end-to-end because it has no access to the Monolithic repo;
therefore this evidence does not claim a failed Scaffolder task resumed from
its production checkpoint. Doing that safely still requires a disposable
Monolithic repository/task with a token scoped to that repository, or an
isolated Backstage deployment. M04's second successful release also remains
open. Both sample PRs were still open and branch-protection-blocked when
checked on 2026-10-23.

## Local regression follow-through — 2026-11-01

The provisioning preflight now handles valid multiline trusted-host records
with whitespace, host aliases and ECDSA keys, while rejecting another host or
port, comments, absent key data and unsupported key types before any GitHub
validation or credential write. The focused Monolithic provision suite passes
18/18, including a bounded HTTP 422 dispatch failure followed by successful
same-task recovery with no duplicate secret or variable names.

This advances source validation and retry coverage only. It is not evidence
of an expired live credential, a production Scaffolder checkpoint retry,
cryptographic SSH key verification or a second live application release.
O03-MONO remains Doing until its live acceptance gaps are resolved.
