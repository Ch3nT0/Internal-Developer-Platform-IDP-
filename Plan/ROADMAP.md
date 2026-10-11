# Implementation roadmap

## Phase 1 — Reproducible foundation

Deliver a working Backstage development environment using Node supported by the project and Yarn Classic 1.22.x. Back up the existing lockfile, migrate package-manager configuration, and verify a fresh installation. Review the missing got patch workaround for compatibility with Classic rather than copying the Berry resolution blindly.

Gate: clean install, application startup, TypeScript check, and appropriate build checks pass. Document actual commands and remaining baseline warnings.

## Phase 2 — Identity and user-owned publishing

Configure a GitHub OAuth App, backend provider, declarative sign-in page, and a verified identity mapping to catalog users. Prove that a logged-in developer can create a repository in their own account using `publish:github` and their temporary OAuth token. Validate requested owner against the authenticated GitHub identity in backend execution, including manually submitted tasks.

Gate: two different test users create repositories under their respective accounts. Missing consent or expired credentials produce an actionable error without falling back to a platform token. Tokens do not appear in generated files or logs.

## Phase 3 — Monolithic template MVP

Create one small application template with a Dockerfile, health endpoint, catalog descriptor, and GitHub Actions workflow. Publish exactly one repository. Automate GitHub Actions secret provisioning using supported provider actions or a custom backend action if necessary. Build and publish to ECR, then deploy over SSH to the configured host.

Gate: a developer scaffolds the application, sees a successful workflow and deployment, then pushes another change and observes the updated service. A failed health check has a documented recovery path.

## Phase 4 — Microservice and GitOps template

Publish exactly two repositories using isolated template directories and the same authenticated user authorization. Build the image in the application repository and push it to Docker Hub. Use an explicitly scoped cross-repository credential to update the image tag in the GitOps repository. Bootstrap an ArgoCD Application against that repository and configure private repository/image access where needed.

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
- Obtain a test GitHub account pair and an OAuth App; identify development and production callback URLs.
- Select an AWS region, ECR repository strategy, and reachable SSH host with Docker and ECR pull access.
- Select a Docker Hub namespace, Kubernetes cluster, and ArgoCD instance.
- Define how deployment credentials enter the scaffolder securely, who may supply them, and how they are rotated.
- Choose a scoped credential for CI access to the second repository. The short-lived scaffolder OAuth token is not a durable CI credential.
- Decide whether repositories are private, and how ArgoCD and Kubernetes will authenticate to private resources.
- Decide whether infrastructure is pre-provisioned or a later provisioning feature. The initial plan assumes existing deployment targets.
