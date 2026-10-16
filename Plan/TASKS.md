# Implementation task checklist

All tasks are initially open. IDs identify dependencies; completion requires the stated evidence.

## Foundation

- [x] **F01 — Align package manager with project constraints.** Back up existing package-manager files; remove active Berry configuration and Yarn 4 packageManager selection; pin Yarn Classic 1.22.x; generate a Classic-compatible lockfile. Review the got resolution against actual dependency metadata and use a supported workaround if still needed. **Done:** `yarn --version` reports 1.22.x and a fresh install succeeds without the missing patch error.
- [x] **F02 — Verify the application baseline.** Depends on F01. Start frontend/backend and run TypeScript and relevant build checks. Record errors and fix blockers. **Done:** portal opens and catalog/scaffolder routes work using the New Frontend System.
- [x] **F03 — Document local setup and deployment prerequisites.** Depends on F01. Provide environment variable names and placeholder values; choose sample application stack; list required GitHub, SSH, Docker Hub, local Docker, K3s, and ArgoCD resources. **Done:** setup steps contain no real secrets and a developer can identify every required input.

## Developer identity and central GitHub publishing

- [x] **A01 — Configure developer sign-in.** Depends on F02. Choose the internal authentication provider and configure the backend provider and declarative sign-in page. GitHub OAuth is optional for user identity and is separate from publishing credentials. **Done:** login/logout works; unauthorized users cannot create applications; provider secrets stay server-side.
- [ ] **A02 — Resolve catalog identity and ownership.** Depends on A01. Map authenticated developers to User entities and service owner teams; record the requesting user. **Done:** an authorized user maps to a valid catalog identity and audit record; unknown identities follow a documented policy.
- [ ] **A03 — Configure central publishing credentials.** Depends on A02. Set one central GitHub owner and backend-managed integration credentials with permissions needed to create repositories, publish workflow files, and provision Actions secrets. Verify installed integration/action schemas; store credentials in environment variables or a secret store. **Done:** `publish:github` creates a repository in the central account without developer-supplied publishing credentials.
- [ ] **A04 — Enforce central owner and credential boundaries.** Depends on A03. Validate the fixed owner and portal authorization in backend execution, including task requests that bypass the UI. **Done:** alternative owners and unauthorized callers are rejected; missing/expired central credentials fail clearly; no credential appears in frontend, logs, or generated content.

## Shared scaffolder capabilities

- [ ] **S01 — Establish template structure and catalog registration.** Depends on F02 and A03. Add separate monolithic and microservice skeletons under a documented catalog root; define metadata, parameters, ownership, and output links. **Done:** templates are discoverable and descriptors validate; generated applications register with the correct owner.
- [ ] **S02 — Implement repository secret provisioning.** Depends on A04. Inspect available GitHub action schemas; use a supported provider action or implement a backend action using the GitHub API and required public-key encryption. Handle credentials through secret inputs. **Done:** required Actions secrets exist after scaffolding, values never appear in task logs, and permission failures are actionable.
- [ ] **S03 — Define retry and partial-failure behavior.** Depends on S01 and S02. Handle existing names, publish failures, secret failures, and catalog registration failures; report resources already created. **Done:** retry behavior is documented and tested; cleanup is explicit and does not delete existing resources automatically.

## Monolithic blueprint

- [ ] **M01 — Build the application skeleton.** Depends on S01. Add source, health endpoint, Dockerfile, local run instructions, and catalog-info.yaml. **Done:** the container builds and the health endpoint responds locally.
- [ ] **M02 — Create Docker Hub build/publish workflow.** Depends on M01. Trigger on the primary branch, check out code, build an immutable image tag, authenticate to Docker Hub with a scoped token, and push the image. **Done:** the image exists in the configured Docker Hub repository and workflow permissions/credential inputs are documented.
- [ ] **M03 — Implement SSH deployment and recovery.** Depends on M02. Configure SSH host verification, server-side Docker Hub authentication for private images, Docker pull, replacement of the prior container, health checking, and rollback/recovery instructions. **Done:** the new image runs on the target host and a failed deployment can recover to a known image.
- [ ] **M04 — Wire the complete monolithic template.** Depends on A04, S02, S03, and M03. Publish exactly one repository with `publish:github`, inject required Docker Hub/SSH secrets, register the component, and expose repository/workflow links. **Done:** scaffolding followed by a code push deploys the service using a repository in the central GitHub account.

## Microservice blueprint

- [x] **K01 — Baseline application and GitOps skeletons (old two-repo/one-service model).** Depends on S01. Three runtime containers and manifests validated. [Evidence](Manh/evidence/K01.md). This does not satisfy the revised shared-repo/multi-service architecture.
- [x] **K01B — Compose a multi-service app and shared GitOps path.** Depends on K01. Render one app repo with multiple service runtimes and manifests in `apps/<app>` of one central GitOps repo. **Done:** two apps, including one with two services, render/build/validate without cross-app file changes. [Evidence](Manh/evidence/K01B.md).
- [x] **K02 — Publish one app repo and reserve its path in shared GitOps.** Uses K01B and A04 owner enforcement; S02/S03 secret/CI/Argo work remains for later tasks. One central `publish:github` creates the app repo and a guarded action writes `apps/<app>` in the shared repo. **Done:** live app repo/path and idempotent retry verified. [Evidence](Manh/evidence/K02.md).
- [ ] **K03 — Build and publish per-service images to Docker Hub.** Depends on K01B and S02. Add CI, immutable source-SHA tags, and scoped Docker Hub credentials under one central account. **Done:** a `main` change publishes only the intended service images/tags and records digests.
- [ ] **K04 — Update shared GitOps through a guarded central updater.** Depends on K02 and K03. Keep repo-write credential out of app CI; authenticate workflow identity, update only its mapped app/service image field, and handle concurrency/branch protection. **Done:** concurrent updates preserve other apps/services and no workflow loop occurs.
- [ ] **K05 — Configure existing K3s and Argo CD for shared GitOps.** Depends on K02 and initial images. Verify current cluster; create one namespace and Argo Application per app, all reading the shared repo by separate paths with auto-sync and scoped read access. **Done:** every service is healthy without conflict with Docker workloads.
- [ ] **K06 — Verify the multi-service GitOps flow.** Depends on K04 and K05. **Done:** code change builds a service image, updates only its GitOps path, reaches a healthy synced deployment, and rollback of one service leaves others unchanged.

## Readiness and handover

- [ ] **O01 — Add useful portal visibility.** Depends on M04 and K06. Configure supported declarative plugins/modules for CI links, repository links, and Kubernetes status as needed. **Done:** a developer can identify ownership and find build/deployment status from the component page.
- [ ] **O02 — Prepare production configuration.** Depends on A04. Configure persistent database, external URLs/TLS, production authentication, and a permission policy replacing the starter allow-all policy for deployment use. **Done:** restart preserves required state and access controls match the intended users.
- [ ] **O03 — Test end-to-end and failure paths.** Depends on M04, K06, and O02. Cover authorized and unauthorized users, wrong owner, expired central credentials, existing repository, secret API failure, build failure, unreachable SSH host, and ArgoCD sync failure. **Done:** evidence records expected behavior and remediation for both blueprints; logs and generated files contain no credentials.
- [ ] **O04 — Write runbooks and project demonstration.** Depends on O03. Document setup, architecture, credentials, template use, retries, rollback, and known limitations. **Done:** another developer reproduces both journeys from the guide and the demo includes a subsequent code change reaching deployment.

## AI operations assistant — Phase 6

- [ ] **AI01 — Define the MVP and data policy.** Depends on O02 and one working deployed template (M04 or K06). Select one sample application, supported incident types, model/provider, telemetry retention, and permitted data exposure. **Done:** scope specifies on-demand, read-only analysis and approved handling of operational data.
- [ ] **AI02 — Instrument and collect telemetry.** Depends on AI01. Add structured logs and request/error/latency metrics; collect infrastructure metrics and deployment metadata. Map service/environment labels to catalog entities. **Done:** known requests and errors can be found in logs and metrics for the chosen service and time window.
- [ ] **AI03 — Build authorized telemetry adapters.** Depends on AI02. Implement backend query tools for bounded logs, metric summaries, and deployment/event history. Enforce identity, entity/environment access, query limits, timeouts, and redaction outside the model. **Done:** unauthorized requests are denied and returned evidence includes source/timestamp/query metadata.
- [ ] **AI04 — Implement evidence-based analysis.** Depends on AI03. Generate structured findings with observations, hypotheses, supporting evidence, uncertainty, missing data, and recommended checks. Treat logs as untrusted input; give the model only read tools. **Done:** analysis distinguishes likely causes from confirmed facts and cannot run shell commands or change infrastructure.
- [ ] **AI05 — Add the Backstage operations panel.** Depends on AI04. Register a module through the New Frontend System; provide service/environment/time-window selection and an Analyze action. Display findings, evidence links, loading/error states, and saved analysis access controls. **Done:** the initiating user can analyze an authorized component from the portal without exposing backend credentials.
- [ ] **AI06 — Evaluate seeded incidents.** Depends on AI05. Test increased errors, increased latency, memory pressure/restarts where applicable, a recent bad deployment, healthy service, missing/stale data, malicious log instructions, and cross-service access attempts. **Done:** record expected versus actual findings, evidence correctness, response time, and model cost; failures and unsupported causes are explicit.
- [ ] **AI07 — Extend coverage and write the demo.** Depends on AI06, M04, and K06. Cover local Docker container and K3s deployments; document adapters, setup, operator workflow, and limitations. **Done:** demonstrate incident → Analyze → cited recommendation → manual remediation → recovery in both supported topologies.

## Completion record

For each completed task, append its ID, changed files or commit, validation command/manual steps, result, and remaining limitations here. Do not mark deployment tasks complete based only on generated YAML.


### Foundation — 2026-10-12

Work was split between two teammates and independently reviewed by the primary agent.
Detailed baseline commands, results, initial failures, and warnings are recorded in
[FOUNDATION_BASELINE.md](FOUNDATION_BASELINE.md). Setup and required inputs are in
[LOCAL_SETUP.md](LOCAL_SETUP.md).

| ID | Changed files | Validation and result | Remaining limitations |
| --- | --- | --- | --- |
| F01 | `Platform/backstage/package.json`, Classic `yarn.lock`; removed active `.yarnrc.yml` and `.yarn/releases/yarn-4.13.0.cjs` | Original package-manager files backed up under `/root/DoAn/.foundation-backups/backstage-pre-classic-20261012/`. `yarn --version` → `1.22.22`; fresh `yarn install --network-timeout 300000` with no prior `node_modules` or lockfile passed (558.30s), with no missing-patch error. Published dependency metadata was checked; targeted `**/@yarnpkg/core/got` selects `11.8.6` while keeping Core `4.9.2`. Primary-agent `yarn install --frozen-lockfile` passed (1.69s), preserved the lockfile checksum, and Classic parser/installed Got checks passed. | Backup is local, outside Git. Original patch selector remains as metadata in the Classic lockfile but resolves to the real Got tarball. Upstream dependency/peer warnings remain. |
| F02 | `Platform/backstage/playwright.config.ts`, `packages/app/e2e-tests/app.test.ts`; validation report | `yarn tsc` passed (11.17s); `yarn build:all` passed for frontend/backend (29.55s); app unit test passed (1 test). Primary-agent `yarn lint:all` passed; scoped Prettier check passed. `env -u GITHUB_TOKEN yarn start` started frontend/backend; frontend HTTP 200 and both `/.backstage/health/v1/readiness` and `/.backstage/health/v1/liveness` returned HTTP 200 with JSON `status: ok`. Chromium E2E passed for guest login, catalog data, entity detail, template discovery, and wizard through Repository Location. Primary agent independently reran `CI=true PLAYWRIGHT_URL=http://localhost:3000 yarn test:e2e --project=app --reporter=list --retries=0`: 1 passed (14.0s). | GitHub publication, production auth, Docker/TechDocs generation, and deployments were not exercised. Empty-string `GITHUB_TOKEN` is invalid; unset it for local browsing. Existing sidebar overlap on the legacy entity page and nonblocking plugin warnings are recorded in the report. |
| F03 | `Plan/LOCAL_SETUP.md`, `Plan/README.md`, `Platform/backstage/README.md`, `.env.example` | Selected sample Node.js 22 HTTP service with `/health`, JSON logs, and port 8080 for later blueprint work. Documented Yarn bootstrap, local start, browser checks, and GitHub/SSH/Docker Hub/Docker/K3s/ArgoCD inputs. Primary-agent checks passed: local Markdown links, shell syntax/source of `.env.example`, 38 unique placeholder names, coverage of every active YAML environment substitution, and `git diff --check`. | Real owner/provider/account values, credentials, infrastructure, and deployed blueprints remain inputs for later tasks. Planned variables are explicitly distinguished from currently wired config. |

### A01 validation — 2026-10-12

Keycloak OIDC is running in Compose with a declarative sign-in module, catalog email
resolver, server-side client/session secrets, and guest provider removed. Both
browser tests passed (20.4s): login, catalog/template journey, logout, and rejection
of an unmapped realm user. Anonymous task creation returned 401; a valid legacy
guest token returned 403. Four task-creation policy tests and TypeScript passed.
See [Keycloak login](../Platform/KEYCLOAK_LOGIN.md) and
[runtime validation](../Platform/VALIDATION.md). A02 ownership/audit and the full
O02 authorization policy remain separate work.

### K01 Microservice skeletons — 2026-10-13

Three runtime app roots (Node.js, Python, Java), one shared GitOps root and the
runtime selector were added under `Platform/backstage/examples/templates/microservice`.
The installed Backstage validator/render action, Docker build/tests and container
health checks passed for all three. K3s `kubectl kustomize` and dry-run accepted
the Deployment/Service, and the public wizard selected Python and reached Review.
See [K01 evidence](Manh/evidence/K01.md). Docker Hub push, GitOps image update
and Argo CD sync remain K03–K05 and were not claimed by this K01 result.

### Tiến độ triển khai Thực — 2026-10-15

Hồ sơ kiểm tra: [evidence từng task của Thực](Thuc/evidence/README.md), gồm
[A02](Thuc/evidence/A02.md), [A03](Thuc/evidence/A03.md),
[A04](Thuc/evidence/A04.md), [S02](Thuc/evidence/S02.md),
[O02](Thuc/evidence/O02.md), [AI01](Thuc/evidence/AI01.md) đến [AI07](Thuc/evidence/AI07.md).
Đợt này bổ sung registry identity/project có audit và lưu DB, custom Keycloak
resolver, creator/task guard, policy default-deny, GitHub credential/error
handling, AI Ops backend/UI với model cục bộ và môi trường incident fixture.

- Backend regression cuối: **10 suites, 114 tests pass**; TypeScript, lint và
  frontend/backend/Docker build pass. **4 browser tests pass** trên URL thật
  sau restart, gồm login/logout, unmapped denial, wizard và API/Operations.
- App thử private `Ch3nT0/thuc-live-1015` đã tạo đúng central owner; audit
  actor/task/time, immutable repo ID, Actions secret metadata và quét generated
  files/task events đã được kiểm chứng. Registry còn `access-pending`.
- Restart giữ nguyên registry hashes, catalog/task/session row counts. Backup
  mới restore thử được **104 bảng**, không thay database live. Scan exact-value
  credential ở source/frontend/runtime log có **0 match**.
- Model local Qwen2.5 1.5B đã chạy fixture và vòng sửa prompt injection;
  healthy/error+latency/missing/malicious-log có reports và health recovery 200.
  Bad deploy/infra adapters và evaluation trên app template chưa hoàn tất.
- Chi tiết bàn giao/config rollback: [HANDOVER](Thuc/HANDOVER.md). A02–A04,
  O02 và AI01–AI07 chưa được đóng ở task tổng khi còn thiếu gate.
- S02 hiện có evidence Docker Hub/microservice; phần SSH/monolithic chưa có
  evidence tương ứng. S01/S03 và readiness tổng vẫn cần cả hai blueprint.
- Argo RBAC mới chỉ có source patch: lệnh apply runtime bị từ chối. Native
  tool/project isolation còn mở; AI07 chờ M04/K06 theo xác nhận người dùng.

### Dọn code kiểm thử và tổ chức evidence — 2026-10-16

Theo yêu cầu người dùng, gỡ các file test mới, fixture/service mô phỏng AI,
scrape config demo và scripts nghiệm thu tạm; giữ code chức năng và helpers
vận hành. Kết quả kiểm chứng cũ được ghi vào từng file task, không giữ bộ test
mới để tái chạy. Số 114 backend/4 browser ở trên là kết quả trước khi dọn.
Không tự đổi task đang Doing thành Done khi còn thiếu gate.
