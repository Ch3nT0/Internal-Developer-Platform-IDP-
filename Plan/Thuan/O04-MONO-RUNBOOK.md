# Monolithic Docker/SSH runbook

**Rechecked 2026-11-29:** the Python second-release PR remains open and blocked;
the host still runs the healthy first source version. Backend/helper fixes for
provisioning, catalog validation and Docker status have been deployed; readiness
and the public O01 smoke passed. See [current status](REMAINING_WORK.md),
[rollout evidence](evidence/FLOW_REVIEW_2026-11-29.md) and the
[independent handover checklist](HANDOVER_CHECKLIST.md).

**Status (2026-10-22):** operator draft. Python scaffold, image publish and first healthy Docker host rollout have been verified; the second code change is in a PR awaiting review, and independent reproduction is still pending.

## Boundaries and prerequisites

A developer selects the Monolithic template in Backstage, chooses Node.js 22, Python 3.12 or Java 21, supplies an application name, description, Catalog owner and system, then creates one repository under the central GitHub owner. The portal never asks the developer for GitHub owner, Docker Hub account, SSH key or deployment host. The backend validates the Keycloak user and owner membership, reserves the app name to the task ID, publishes one `app` root for the chosen runtime, writes the four fixed GitHub Actions secret names, sets the three SSH target variables and CI gate, and registers the component. GitHub Actions on `main` tests/builds and pushes an image tagged with the full source SHA, passes its immutable digest to the SSH deploy job, and verifies the host's `/health` and `/version` before success.

The operator owns the central GitHub credential, Docker Hub build/push PAT, pinned SSH deploy key and host allocation. They belong in gitignored backend/host secret stores, not in the generated repository or a task parameter. The SSH public key must be bound to the forced command in `Platform/deploy/monolithic/host-helper.sh`; see that directory's README for filesystem permissions and the exact request contract. The Monolithic provisioning action creates a public Docker Hub repository before enabling CI, so the host can pull anonymously. Keep the GitHub Actions build/push PAT out of the host. Record the Docker network, reserved loopback port and optional persistent volume in a root-owned `/opt/idp/apps/<app>/deploy.conf` before enabling CI. Expose the loopback service through an operator-managed reverse proxy only after health checks pass.

## Create and verify an application

1. In Backstage, open **Create → Monolithic application**, choose the runtime and an owner Group to which the signed-in user belongs. The name must be a unique lowercase slug. Submit and save the task ID.
2. Check each task step: resolve central owner → render → publish → provision delivery → register. A completed scaffolder task proves creation and credential metadata; it does **not** prove that GitHub Actions deployed the app.
3. Open the component's **CI/CD** tab. Inspect the `main` run and each build/deploy job. The Docker deployment card reports a live SSH observation with a timestamp; click **Refresh Docker status** before acting on it. Compare the running source SHA with the newest `main` workflow commit. `absent` means the host allocation exists but no managed container is present. If the tab shows no run or an error, check the project's immutable GitHub repository ID, central reader credential, pinned SSH observer and host allocation. Open GitHub for full job logs.
4. For a successful build, record the source SHA and image digest from the Actions job summary. On the VPS, verify `docker inspect mono-<app>` shows label `mono.managed=true`, label `mono.source-sha` equal to the run SHA, and `.Image` equal to the intended local image. Query `http://127.0.0.1:<reserved-port>/health` and `/version`; the latter must report the full SHA. Do not mark M04 Done until all three match.
5. Make a visible source change on a feature branch, open a PR and merge it through the repository's branch rule. Verify the new `main` run, image digest, container source SHA and version endpoint again. Keep the old image locally through the rollback window.

The current workflow checks the live `main` head before SSH deploy and refuses
an older rerun. Workflow runs created before that guard was merged still use
their original workflow file; verify their source SHA against current `main`
before rerunning an old deployment job.

The pull-request workflow runs the selected runtime's Docker test stage without registry or SSH secrets;
its build and deploy jobs are skipped until a change reaches `main`. Review
the PR test result before approval. A green PR test alone is not deployment
evidence.

## Recovery

| Symptom | Check and action |
| --- | --- |
| Name already reserved | Use the original task ID and its retry endpoint/checkpoint. A new task with the same name is intentionally denied. Inspect the existing repository's `.portal-provisioning-task`, `.template-root` and catalog owner before retrying. Never delete or overwrite a foreign repository. |
| Publish or secret step fails | Save task ID, phase, repo URL and missing secret **names** from the sanitized task log. Restore backend GitHub permissions/configuration and retry the same task. CI is gated until all required secret and variable names are present. |
| Catalog register fails | Retry the same task; the register action reuses only the exact catalog location. Check the component entity ref and owner before treating it as complete. |
| Build fails | Deploy job must be skipped. Inspect tests, Dockerfile, Buildx and Docker Hub login/push log. Correct the source on a branch and merge through protection; confirm no new image/digest was published for the failed SHA. |
| SSH connection or host-key check fails | Compare the known-hosts entry with the host key through a trusted operator channel, then repair the secret if the host was intentionally changed. Never disable `StrictHostKeyChecking`. Check target host, port and firewall. |
| Image pull fails | Verify image digest, public repository visibility and anonymous pull access. The helper leaves the previous healthy container running if pull fails. |
| New container fails health/version | The helper removes it and restores the previous local image ID, then verifies old health. Record failed SHA, old SHA and rollback result from the deploy job. If rollback also fails, stop automation and inspect Docker events, port collision, volume and container logs with operator access. |

For persistent data, use the allocated named volume mounted at `/app/data`. Back up that volume with an operator-owned procedure before destructive schema or format changes; the helper preserves the volume across rollout and rollback but does not roll back data migrations. A fresh host restore needs the platform helper, root-owned allocation, Docker network/volume, pinned SSH key, read-only registry login, and a known-good image. Re-run health and version checks before routing traffic.

## Current live test limitation

`mono-live-1021a` has a valid scaffold, private GitHub source repository, secret metadata and portal CI visibility. Its Docker Hub image repository is public and anonymously readable, with no tag yet. The initial run failed before push because Buildx was missing for GHA cache export. [PR #1](https://github.com/Ch3nT0/mono-live-1021a/pull/1) carries the fix and requires one approving review before merge. No digest, live app container, second code update or independent operator reproduction can be claimed yet.
The [PR test run](https://github.com/Ch3nT0/mono-live-1021a/actions/runs/39707769713)
passed; build and deploy were correctly skipped on the PR ref.

`mono-python-1022a` now provides a healthy first-release baseline. Its
[Actions run](https://github.com/Ch3nT0/mono-python-1022a/actions/runs/39711983247)
published source SHA `b081bf1c516ff2cedd70762391bc52dd04c14948`
at first-deploy digest
`sha256:1b0468667e1ebbbf908614269e1153e85dbd4f21198833df1523a99bbf4ca25d`.
A later same-SHA [recovery run](https://github.com/Ch3nT0/mono-python-1022a/actions/runs/39740936454)
published digest
`sha256:c2dba7446715a6b3c2b3c07e8c2e0d9fd255c8fdac4b6e4e58d27d0438e35c22`;
the Docker host currently runs that digest healthy on loopback port 18081.
The first deploy attempt exposed a `/version` JSON spacing mismatch; the host
helper was fixed and rerun attempt 2 succeeded. A visible second source change is in
[Python PR #1](https://github.com/Ch3nT0/mono-python-1022a/pull/1), whose
PR test passed. It needs review before a second host release can be verified.
