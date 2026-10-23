# O01-MONO — Portal delivery visibility

**Date:** 2026-10-22. **Status:** Done on the first healthy Python release;
M04's second release remains pending PR review.

## Implemented view

The Catalog Component's existing declarative CI/CD tab now shows Catalog
owner, an authenticated GitHub Actions run/job list, and a read-only Docker
deployment card. The card shows container state, live health/version check,
source SHA, image ID, running image digest, Docker Hub repository, start time
and observation time. It compares the running SHA with the latest `main`
workflow commit and warns when they differ. Matching SHA is explicitly
qualified: operators compare the running digest with the CI release digest.
The comparison is shown only on the first, fully loaded Actions history page;
older pages cannot be labeled as the latest `main` workflow. Changing pages
also clears the previous page's result while the next page loads.
The UI says the data is a snapshot and provides Refresh.
The generated Monolithic catalog descriptor carries
`portal.doan.dev/delivery: monolithic`; older Monolithic components without
the annotation are detected after a successful host status response.

The backend endpoint `GET /api/ai-ops/projects/:app/monolithic/status` first
checks the signed-in user's project binding. It invokes `status <app>` through
the existing pinned SSH forced-command identity. The host helper validates
the root-owned app allocation and managed Docker labels, then checks
`/health` and `/version` on loopback. It returns only bounded status fields;
it does not expose Docker logs, allocation files or credential values. SSH
failures return a generic error. The endpoint uses `Cache-Control: no-store`.
The Backstage production image now includes `openssh-client`.

## Live checks

- `bash -n Platform/deploy/monolithic/host-helper.sh`, `git diff --check`,
  `yarn tsc --noEmit` and `monolithicStatus.test.ts` (2/2) passed.
- The source helper was installed at `/opt/idp/bin/mono-deploy-helper`. A pinned
  SSH status request for `mono-python-1022a` returned `running`, `healthy`,
  source SHA `b081bf1c516ff2cedd70762391bc52dd04c14948` and then-current
  image ID `sha256:1b0468667e1ebbbf908614269e1153e85dbd4f21198833df1523a99bbf4ca25d`.
  After the same-SHA registry rerun, the helper and host were reconciled to
  `sha256:c2dba7446715a6b3c2b3c07e8c2e0d9fd255c8fdac4b6e4e58d27d0438e35c22`;
  read-only SSH status now returns this value as `imageDigest`. No secret was printed.
- An unchanged deploy request for the same SHA and then-current digest returned
  `Already healthy` without replacing the container, confirming the status
  branch did not break the deploy path. A later changed digest at the same SHA
  correctly triggered replacement; see M03/O03 evidence.
- Rebuilt and deployed Backstage. On the live Catalog Component's CI/CD tab,
  Keycloak admin saw `running · healthy`, the expected SHA/image, Catalog
  owner, `Ch3nT0/mono-python-1022a`, Docker Hub repository and three Actions
  runs. `mono-live-1021a` showed `absent`, as it has no deployed container.
  A Microservice Component showed its CI tab without a Docker card.
- The O01 Playwright test covers normal, absent, simulated observer error and
  unrelated user B. The error card stays visible after Refresh and reports
  unavailability; B's direct API request returned 403. An anonymous direct
  request returned 401. The final Playwright run passed 1/1.
- After exposing `imageDigest`, Backstage was rebuilt and the live Playwright
  test passed 1/1 again. It displayed the reconciled digest from the pinned
  SSH status response and explicitly told the operator to compare it with the
  build job's release digest. Backstage readiness returned HTTP 200.
- Changed source files were compared against configured backend credential
  values and common token/key signatures: zero matches. Repository, workflow
  and Docker Hub links are derived from validated project/host identifiers.
- Targeted ESLint on all O01 TypeScript/TSX files passed. Repository-wide
  `yarn lint:all` still reports earlier errors in `githubActionsReader.ts`,
  `scaffolderMonolithicTemplate.test.ts` and Kubernetes panel files; the O01
  files have no remaining lint errors.

## Remaining boundary

The Python PR containing the second source update still requires reviewer
approval. O01 can display a mismatch between host and the newest `main` run,
but the second-release comparison cannot be observed until that PR merges.
The Docker card reports application health and release identity; container
logs and CPU/memory history are outside this O01 view.
