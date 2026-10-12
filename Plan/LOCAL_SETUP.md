# Local setup and deployment prerequisites (F03)

The source of truth is [AI_AGENT_CONTEXT.md](../AI_AGENT_CONTEXT.md).
This guide records inputs for foundation and the subsequent blueprints; it does not
install infrastructure or implement credential provisioning. Run portal commands from
`END/Platform/backstage` (or `Platform/backstage` when the repository root is `END`).
The [portal README](../Platform/backstage/README.md) contains the local run commands;
[.env.example](../Platform/backstage/.env.example) contains placeholder values only.

## Sample stack decision

Use a minimal Node.js 22 HTTP service with the built-in `node:http` module, JSON
responses, a `GET /health` endpoint, structured JSON logs, and container port 8080.
Use this same service for both blueprint demonstrations so deployment differences
can be assessed with the same application. This is a foundation choice for future
M01/K01 work, not an implemented service. The starter example template remains an
example and is not either completed blueprint.

Build Linux container images compatible with the target host architecture. Tag
images with the full application Git commit SHA; record that SHA in deployment
metadata and retain a known healthy image for rollback. No sample database is
required initially. The monolithic output is one repository containing application
and workflow; the microservice output is exactly two repositories containing application
and workflow separately from Kubernetes GitOps manifests. Use `main` as the sample
primary branch, with the actual branch confirmed per central account policy.

## Workstation and portal prerequisites

- Linux shell, Git, Node.js 22, and Yarn Classic 1.22.x. `package.json` allows Node
  22 or 24; use 22 for the sample. F01 supplies the Classic lockfile and pin.
- Network access to package registries for install and GitHub for integration work.
- Native build tooling (Python 3, make, a C/C++ compiler) for dependencies that
  cannot use a prebuilt binary, including SQLite. On Ubuntu these are provided by
  `python3` and `build-essential`.
- Available local ports 3000 (frontend) and 7007 (backend). Keycloak OIDC requires the running Compose realm and private auth variables.
  Local development uses in-memory SQLite; Compose uses persistent PostgreSQL.
- Docker Engine and its CLI for local image builds, TechDocs generation, and
  monolithic deployment validation. `docker version` must show a reachable daemon.
  K3s uses its separate container runtime; local Docker images must be pushed to
  the registry before K3s can pull them.

Follow the portal README for install/start/typecheck/build commands. Credential-free
local browsing uses `env -u GITHUB_TOKEN yarn start`; an empty string is rejected by
configuration validation. Central GitHub credentials are needed for later GitHub
operations, not for local catalog/scaffolder browsing. F02 records
actual startup and build evidence in [TASKS.md](TASKS.md); commands listed here do
not by themselves establish that baseline verification has passed.

## Credential and configuration boundaries

Development YAML references `GITHUB_TOKEN`, `AUTH_OIDC_CLIENT_ID`,
`AUTH_OIDC_CLIENT_SECRET`, and `AUTH_SESSION_SECRET`. Production
YAML also references `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, and
`POSTGRES_PASSWORD`. Other example variables below are proposed input names for
future tasks, not active Backstage configuration keys. Setting them today does not
enforce ownership, provision Actions secrets, or deploy services. Active Keycloak
setup is documented in [Keycloak login](../Platform/KEYCLOAK_LOGIN.md).

| Input | Required value/resource | Consumer and status |
| --- | --- | --- |
| `GITHUB_TOKEN` | Backend-managed central account integration credential | Current `integrations.github`; never a developer's publishing token |
| `CENTRAL_GITHUB_OWNER` | One fixed GitHub user or organization owner | A03/A04 must wire and enforce this backend-side |
| `AUTH_OIDC_CLIENT_ID`, `AUTH_OIDC_CLIENT_SECRET`, `AUTH_SESSION_SECRET` | Confidential Keycloak client and stable private session secret | Active OIDC authentication, A01 complete |
| `AUTH_OIDC_METADATA_URL` | Compose-internal discovery URL via private metadata adapter | Active production OIDC; public callback is `http://localhost:7007/api/auth/oidc/handler/frame` |
| `CATALOG_OWNER` | Existing User/Group entity and requester-to-entity mapping | A02; distinct from GitHub repository owner |
| `APP_REPO_NAME`, `GITOPS_REPO_NAME`, `PRIMARY_BRANCH`, `REPOSITORY_VISIBILITY` | Unique names, actual branch, and private/public policy | S01/K02; only microservice creates a GitOps repository |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Reachable persistent PostgreSQL with private password | Current production YAML; O02 must verify persistence and access |

Generated repositories always belong to the central owner. Developer sign-in
identifies the requester and catalog team; neither the developer's username nor an
OAuth token determines repository ownership. No central password is shared with
developers. Internal sign-in uses the running Keycloak backstage realm. Login/logout and
unknown-identity rejection were verified against Compose; see the login guide.

For the central account, confirm whether ownership is a user or organization,
repository creation privileges, organization approval/SSO policies, and ability to
publish workflow files and manage Actions secrets. Choose a supported GitHub App
or token strategy in A03 after inspecting installed integration/action schemas.
The current PAT-based config is not proof that a fine-grained token can create
new repositories. Test each required API capability using the selected credential;
record least-privilege scopes for that strategy. Cross-repository CI write access
and ArgoCD read access use separate credentials from central scaffolder credentials.

## Monolithic deployment inputs

| Input | Required value/resource |
| --- | --- |
| `DOCKERHUB_USERNAME`, `DOCKERHUB_NAMESPACE`, `DOCKERHUB_IMAGE` | Registry login, approved namespace, and image repository; verify namespace write access |
| `DOCKERHUB_TOKEN` | Scoped image push token, later provisioned as an Actions secret by S02 |
| `DOCKERHUB_PULL_TOKEN` | Separate read-only token on the deployment server for private images; optional for public pulls |
| `SSH_HOST`, `SSH_PORT`, `SSH_USER` | Reachable existing server and restricted deploy account; confirm CI runner connectivity |
| `SSH_PRIVATE_KEY` | Dedicated deployment key whose public key is installed for that account; store multiline value privately |
| `SSH_KNOWN_HOSTS` | Host key line obtained through a trusted, independent verification channel |
| `HOST_BIND_ADDRESS`, `HOST_APP_PORT`, `APP_PORT` | Sample `127.0.0.1:18080` to container port 8080; confirm free port and proxy route |
| `SERVICE_HOSTNAME` | Actual DNS name, TLS certificate, and proxy configuration when external access is needed |

The host needs Docker Engine, persistent application storage if introduced,
resource limits, a scoped deployment mechanism, and network access to Docker Hub.
Docker daemon access grants substantial host privileges; confirm the deployment
account's approved helper/command boundary in M03 rather than assuming unrestricted
sudo. See [host deployment contract](../Platform/deploy/host-deployment-helper-contract.md).
Reserve public 80/443 for the host proxy and avoid binding generated apps there.
Confirm firewall/SSH routing, registry authentication for the deploy user, disk
capacity, health checks, previous image retention, and recovery before enabling CD.
S02/M04 must automate secret provisioning; manually setting environment variables
in the portal is not equivalent to creating repository Actions secrets.

## Microservice/K3s and ArgoCD inputs

| Input | Required value/resource |
| --- | --- |
| `GITOPS_PUSH_TOKEN` | CI credential scoped to update the intended GitOps repository/branch; confirm branch protection policy |
| `ARGOCD_GIT_READ_TOKEN` | Read-only access to private GitOps repositories, or an approved read-only deploy key |
| `KUBECONFIG_PATH` | Private local admin/operator kubeconfig file path, not file contents in source or frontend |
| `K3S_NAMESPACE` | Platform-approved destination namespace with resource quota and policy |
| `ARGOCD_SERVER` | Operator access URL for the installed ArgoCD instance |
| `ARGOCD_PROJECT`, `ARGOCD_APPLICATION` | Restricted AppProject and unique Application name |
| `GITOPS_MANIFEST_PATH` | Actual repository path containing desired manifests; sample `deploy/overlays/dev` |
| `K3S_IMAGE_PULL_SECRET` | Namespaced pull secret for private Docker Hub images, backed by read-only credentials |
| `SERVICE_HOSTNAME` | Ingress DNS/TLS and approved route through the host proxy |

K05 must install/version-pin K3s and ArgoCD on this same server, confirm node
readiness, persistent storage, and resource headroom alongside Docker workloads.
Plan non-overlapping Docker/pod/service networks and keep Kubernetes API access
private. Configure ingress so it does not compete with the host proxy for public
80/443. Provide ArgoCD repository URL, branch, manifest path, destination cluster,
namespace, and restricted AppProject; decide automated sync, prune, and self-heal
policies explicitly. Provision namespace/pull access before relying on private images.
See [K3s baseline](../Platform/k3s/README.md) and
[GitOps bootstrap](../Platform/gitops/README.md).

Before the end-to-end test, validate operator kubeconfig access with
`kubectl get nodes` and `kubectl get namespaces`, then inspect the ArgoCD Application
in the UI or CLI. A running cluster alone does not establish Git access, image pull
permissions, healthy reconciliation, or rollback. Retain explicit image SHA history;
K06 verifies recovery by reverting a GitOps image change.

## Operator handover checklist

Record the central owner, provider choice, catalog team, repository policy,
registry namespace, server/SSH host key, approved deploy account, port plan,
cluster/network/storage allocation, ArgoCD destination, and credential custodians.
Store actual values in a private secret store or ignored local files. Keep the
credential source, access policy, expiration/rotation process, and consumers visible
to authorized operators; do not include secret values in documentation or logs.
Infrastructure version pins, real account identifiers, capacity, production URLs,
and successful deployment evidence remain inputs for later tasks. No external
repository, image, host, cluster, or ArgoCD Application is created by this guide.
