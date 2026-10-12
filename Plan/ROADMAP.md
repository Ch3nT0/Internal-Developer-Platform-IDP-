# Implementation roadmap

## Phase 1 — Reproducible foundation

Deliver a working Backstage development environment using Node supported by the project and Yarn Classic 1.22.x. Back up the existing lockfile, migrate package-manager configuration, and verify a fresh installation. Review the missing got patch workaround for compatibility with Classic rather than copying the Berry resolution blindly.

Gate: clean install, application startup, TypeScript check, and appropriate build checks pass. Document actual commands and remaining baseline warnings.

## Phase 2 — Developer identity and central GitHub publishing

Configure developer sign-in and catalog identity mapping. GitHub OAuth may identify users if selected; the internal sign-in provider remains a decision. Configure one central GitHub owner and its backend-managed integration credentials. Use `publish:github` to create every generated repository in that account. Enforce owner and scaffolder permissions in backend execution, including direct task submissions. Record which developer requested each application.

Gate: authorized developers can create repositories in the same central account. Attempts to choose another owner or create applications without portal authorization are rejected. Missing or expired central credentials fail clearly. Tokens do not appear in generated files or logs.

## Phase 3 — Monolithic template MVP

Create one small application template with a Dockerfile, health endpoint, catalog descriptor, and GitHub Actions workflow. Publish exactly one repository. Automate GitHub Actions secret provisioning using supported provider actions or a custom backend action if necessary. Build and publish to Docker Hub, then deploy over SSH to this existing server using Docker containers.

Gate: a developer scaffolds the application, sees a successful workflow and deployment, then pushes another change and observes the updated service. A failed health check has a documented recovery path.

## Phase 4 — Microservice on K3s and GitOps template

Publish exactly two repositories using isolated template directories and the central GitHub integration credentials. Build the image in the application repository and push it to Docker Hub. Use an explicitly scoped cross-repository credential to update the image tag in the GitOps repository. Install K3s and ArgoCD on this server, plan resource/port allocation alongside Docker containers, and bootstrap an ArgoCD Application against that repository and configure private repository/image access where needed.

Gate: an application change produces a new image and GitOps commit; ArgoCD automatically deploys it. Backstage displays links to both repositories and the component. Failed publication of the second repository can be retried without silently producing duplicates.

## Phase 5 — Operational readiness and handover

Add useful catalog ownership and deployment links, permission policies, persistent storage, production configuration, and runbooks. Validate both complete journeys and negative cases. Prepare a reproducible demonstration and explain the architecture and credential boundaries.

Gate: both blueprints work from a fresh setup, rollback is demonstrated, secrets stay out of logs and version control, and another developer can follow the setup guide.

## Phase 6 — AI operations assistant

Build a read-only assistant inside Backstage that analyzes a selected application and time window. Collect structured logs and service/infrastructure metrics, correlate them with deployments and Kubernetes events, and return an evidence-based summary, likely causes, and recommended operator checks.

Start with one deployed sample application and on-demand analysis. Expand to both deployment blueprints after the first incident demo works. See [AI_OPS.md](AI_OPS.md) for scope and architecture.

Gate: seeded incidents produce useful recommendations with source links and timestamps; healthy applications and missing telemetry are handled honestly; unauthorized application data is inaccessible. The MVP performs no deployment changes.

## Delivery approach

Implement the monolithic path first to prove authentication, publishing, secret injection, and deployment before adding the second repository and GitOps coordination. Keep each milestone small enough to review and demonstrate independently. No fixed completion dates are assumed; estimate after the foundation and infrastructure availability are known.

## Decisions and external prerequisites

Record answers during foundation work; they do not block writing this plan.

- Choose the first application language/framework; a minimal Node.js HTTP service is a proposed default, not a confirmed requirement.
- Choose the central GitHub account and internal developer sign-in provider. If using OAuth for sign-in, identify development and production callback URLs.
- Configure Docker Hub publishing credentials and SSH access to this existing server; install Docker and configure private-image pull credentials where needed.
- Select a Docker Hub namespace and install a single-server K3s cluster with ArgoCD on this server. Plan host ports, ingress, storage, and CPU/memory allocation alongside Docker workloads.
- Define how deployment credentials enter the scaffolder securely, who may supply them, and how they are rotated.
- Choose a scoped credential for CI access to the second repository. Define CI credentials separately from developer sign-in and centrally managed scaffolder credentials.
- Decide whether repositories are private, and how ArgoCD and Kubernetes will authenticate to private resources.
- Decide whether infrastructure is pre-provisioned or a later provisioning feature. The initial plan assumes existing deployment targets.
