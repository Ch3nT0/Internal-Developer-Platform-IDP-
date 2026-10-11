# Internal Developer Platform — project plan

Project context: [AI_AGENT_CONTEXT.md](../AI_AGENT_CONTEXT.md).

Updated requirement: generated repositories belong to one centrally managed GitHub account. This plan follows the user’s latest decision, which supersedes the personal-account publishing requirement in the context file.

This folder contains planning documents; creating it does not implement or deploy the platform.

- [ROADMAP.md](ROADMAP.md): implementation order, deliverables, and milestone gates.
- [TASKS.md](TASKS.md): actionable backlog with dependencies and acceptance criteria.
- [AI_OPS.md](AI_OPS.md): Phase 6 scope, architecture, and incident demonstration.

## Target outcome

A developer signs in to Backstage using GitHub, selects a software template, and receives repositories in one centrally managed GitHub account plus a working deployment pipeline.

| Blueprint | Repositories | Image registry | Deployment |
| --- | --- | --- | --- |
| Monolithic | Exactly one, including application and workflow | AWS ECR | SSH to VM/VPS/EC2; pull and replace Docker container |
| Microservice | Exactly two: application and GitOps | Docker Hub | Application CI updates GitOps repository; ArgoCD syncs Kubernetes |

## Current baseline

Observed in the repository when this plan was written:

- Backstage uses the New Frontend System in `Platform/backstage/packages/app/src/App.tsx`.
- Scaffolder and its GitHub backend module are registered.
- Authentication currently registers the guest provider.
- The example template uses `publish:github`; enforce a fixed central repository owner before production use.
- GitHub integration currently references a shared `GITHUB_TOKEN`.
- Root `package.json` still specifies Yarn 4.13.0, conflicting with the required Yarn Classic 1.22.x. The recent got workaround and Yarn 4 lockfile must be reviewed during migration.
- Catalog, Kubernetes, and permissions backend plugins exist, but presence alone does not prove their production configuration is complete.

## Working rules

Use Yarn Classic and the declarative frontend features/modules approach. Use `publish:github` with backend-managed integration credentials for the fixed central GitHub account. Keep developer identity and catalog ownership separate from repository ownership. Enforce portal authorization before allowing publication.

Check installed Backstage versions and action schemas before implementing configuration or template expressions. Verify provider configuration and credential schemas before copying examples into executable configuration. Repository owner must come from central configuration, not the developer’s GitHub username.

Start with task F01, then follow the dependencies in TASKS.md. Check off a task only after recording evidence for its acceptance criteria.
