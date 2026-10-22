# S03-MONO — Partial failure and retry contract

**Date:** 2026-10-21–22. **Status:** Doing. Guarded actions passed local tests;
one real failed task was recovered from its checkpoint without a duplicate
repository.

The Monolithic template uses the common central-owner publish guard and catalog
registration action. A dedicated `portal:github:provision-monolithic-delivery`
step is now wired after publish and before registration. It validates the
task-owned repository marker and Monolithic workflow, writes Docker Hub and
SSH secrets, confirms four secret names and three SSH variable names, then
enables and dispatches CI. It fails closed when backend SSH configuration is
missing or the trusted known-hosts entry does not match the target. It was
used on live repository `Ch3nT0/mono-live-1021a`; its four secret names,
three SSH variable names and CI gate were confirmed through GitHub metadata.
The forced-command helper is installed for this test service on the VPS.

| Failure state | Resource state and evidence | Safe retry |
| --- | --- | --- |
| Repo name exists, owned by another request | Guard checks `.template-root`, `.portal-provisioning-task`, `catalog-info.yaml` owner and central owner before reusing. Collision error includes task ID, phase and repo URL; repo is untouched. | Choose another name or resolve ownership manually. Never overwrite/delete the existing repo. |
| Same task already published repo | Guard validates the same markers and returns its URL, branch contents URL and commit SHA without creating another repo. | Retry the same task/checkpoint; continue to secret provisioning. |
| Publish API/credential failure | Error includes task ID, phase and central repo URL, without raw GitHub response/token. Repo may have been created before the response failed. | Inspect central repo and its task marker before retrying the same task; the guard reuses only matching content. |
| Public Docker Hub repository creation failure | Monolithic action stops at `ensure-public-image-repo` before writing GitHub Actions secrets or activating CI; it never changes an existing private repository's visibility. | Restore Docker Hub API access or resolve the conflicting repository, then retry the same task. |
| Secret write/metadata failure after repo creation | Dedicated Monolithic action reports `taskId`, phase, repo URL and missing fixed secret names; this attempt does not activate CI until all four names are confirmed. | Restore GitHub API access; rerun provisioning against the same guarded repo. Check a previously activated gate if this is a retry; do not republish or print secret values. |
| SSH variable failure | Monolithic action reports the missing variable name; this attempt does not activate CI until all three names are confirmed. | Correct backend target/config and retry the same step. |
| CI dispatch failure after activation | Monolithic action reports partial success and instructs retry of provisioning; fixed writes are idempotent. | Retry provisioning/dispatch against the same repo; inspect workflow run and gate state. |
| Catalog registration failure | Register action reports task ID, phase and catalog location; exact existing location is reused, including an add-success/response-failure case. | Restore catalog access and rerun registration for the same `/catalog-info.yaml`. Reject a different entity name/owner; do not create another location. |

Observed local tests cover foreign collision, same-task reuse, secret API
denial/missing names, SSH variable failure, dispatch partial failure/retry,
exact catalog location reuse and add-response failure, plus template
rendering. Tests use controlled fakes, so they do not prove live GitHub or
catalog state. The focused command covering the five actions/render suites
passed **59/59**; subsequent policy, render and provision regression tests and
TypeScript compilation passed after live fixes.

The first live task `3eee42c8-07cf-4a4d-9bfd-65c0cd4b9989` reserved
`mono-live-1021a`, then failed at `fetch:template` because the permission
allowlist omitted that action. A new task
`293c74ac-aec0-4cda-b11e-f68b9092e406` with the same name was rejected at
reservation as belonging to another request. After fixing the policy, the
original task was retried through Backstage's `/v2/tasks/:taskId/retry`
endpoint. It resumed at render, published one repository, provisioned delivery
credentials and registered one catalog component. This demonstrates checkpoint
recovery and preservation of the original reservation. The live repository
contains `.portal-provisioning-task` and `.template-root` markers. A direct
foreign-repository collision and catalog add-response failure remain covered
only by controlled local tests.

The new multi-runtime render action now builds common and selected-runtime
files in a temporary workspace directory and moves the completed tree to
`app` only after both renders and the merge succeed. A controlled Python
runtime-render failure left the workspace empty; retrying the same action in
that workspace produced exactly one complete `app` root. The focused render
suite passed 6/6, TypeScript compilation passed, and the corrected backend was
rebuilt/restarted with readiness HTTP 200. This covers render-phase recovery;
it does not prove live publish/secret/catalog failure recovery.

A new live Python task `53598f67-72aa-4552-a951-a63559504f05` failed at
`portal:monolithic:render-app` because the explicit Scaffolder permission
allowlist omitted that action. GitHub and Docker Hub both returned 404 for
`mono-python-1022a` before retry. The policy was corrected and the same task
ID retried from its checkpoint. It completed with one private GitHub repo, one
public Docker Hub repository and one Catalog component. This confirms
render-phase live recovery without creating a duplicate; controlled live
secret/catalog failure retries remain outstanding.

For each live failure, capture the Backstage task ID, repository URL if
created, failing step/phase, which fixed secret **names** remain unconfirmed,
catalog entity ref/location if registered, and the retry checkpoint. Do not
record secret values. S03 completion still requires controlled live
failure/retry of later publish, secret and catalog phases, with resource counts
before/after. No live credential injection was attempted on the protected
repository.
