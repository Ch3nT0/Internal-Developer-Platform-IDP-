# Internal Developer Platform — project plan

Source of truth: [AI_AGENT_CONTEXT.md](../AI_AGENT_CONTEXT.md).

Generated repositories belong to one centrally managed GitHub account, as defined in the project context.

This folder contains planning documents; creating it does not implement or deploy the platform.

- [ROADMAP.md](ROADMAP.md): implementation order, deliverables, and milestone gates.
- [TASKS.md](TASKS.md): actionable backlog with dependencies and acceptance criteria.
- [LICH_SU_CAU_HINH.md](LICH_SU_CAU_HINH.md): các bước đã cấu hình, bằng chứng kiểm chứng và ranh giới phần chưa hoàn thành.
- [AI_OPS.md](AI_OPS.md): Phase 6 scope, architecture, and incident demonstration.
- [LOCAL_SETUP.md](LOCAL_SETUP.md): local development, sample stack, and deployment input inventory.
- [PHAN_CONG_3_NGUOI.md](PHAN_CONG_3_NGUOI.md): thứ tự triển khai và ranh giới bàn giao giữa 3 người.
- [Thực](Thuc/README.md): Keycloak/identity, GitHub trung tâm, security và toàn bộ AI Ops.
- [Thuận](Thuan/README.md): scaffolder dùng chung, monolithic blueprint và tài liệu vận hành.
- [Mạnh](Manh/README.md): microservice, K3s/ArgoCD và kiểm thử end-to-end/failure.
- [Platform stack](../Platform/README.md): Compose startup, tool URLs, and credential locations; [runtime validation](../Platform/VALIDATION.md).

## Target outcome

A developer signs in to Backstage using the selected internal identity provider, selects a software template, and receives repositories in one centrally managed GitHub account plus a working deployment pipeline.

| Blueprint | Repositories | Image registry | Deployment |
| --- | --- | --- | --- |
| Monolithic | Exactly one, including application and workflow | Docker Hub | SSH to this server; pull and replace Docker container |
| Microservice | Exactly two: application and GitOps | Docker Hub | Application CI updates GitOps repository; ArgoCD syncs K3s on this server |

## Current baseline

Foundation status (see task completion evidence in [TASKS.md](TASKS.md)):

- Backstage uses the New Frontend System in `Platform/backstage/packages/app/src/App.tsx`.
- Scaffolder and its GitHub backend module are registered.
- Authentication uses Keycloak OIDC with catalog identity resolution; guest sign-in is disabled.
- The example template uses `publish:github`; enforce a fixed central repository owner before production use.
- GitHub integration currently references a shared `GITHUB_TOKEN`.
- F01–F03 are complete: Yarn Classic 1.22.22, a fresh-install-verified Classic lockfile, frontend/backend checks, catalog/scaffolder browser verification, and local setup documentation. See [FOUNDATION_BASELINE.md](FOUNDATION_BASELINE.md) for dependency workaround details and remaining limitations.
- Catalog, Kubernetes, and permissions backend plugins exist, but presence alone does not prove their production configuration is complete.

## Working rules

Use Yarn Classic and the declarative frontend features/modules approach. Use `publish:github` with backend-managed integration credentials for the fixed central GitHub account. Keep developer identity and catalog ownership separate from repository ownership. Enforce portal authorization before allowing publication.

Check installed Backstage versions and action schemas before implementing configuration or template expressions. Verify provider configuration and credential schemas before copying examples into executable configuration. Repository owner must come from central configuration, not the developer’s GitHub username.

Start with task F01, then follow the dependencies in TASKS.md. Check off a task only after recording evidence for its acceptance criteria.
