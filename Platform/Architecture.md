Act as a Principal Platform Engineer and Cloud/DevOps Architect. Design a comprehensive system architecture for an Internal Developer Platform (IDP) hosted entirely on a SINGLE SERVER (Single-Host Topology on Ubuntu Linux) based on the specifications, tool stack, CI/CD pipelines, and software templates outlined below.

---

### 1. Infrastructure & Single-Server Topology
All platform tools and workloads run on a single host (bare-metal VM / dedicated Ubuntu Linux server):
- **Host OS & Runtimes:** Ubuntu Linux with Docker Engine and a lightweight K3s cluster installed side-by-side.
- **Workload Partitioning:**
  1. **Platform Core Services:** Run as K3s workloads or containerized services (Spotify Backstage, Keycloak, HashiCorp Vault, Argo CD, Prometheus, Grafana).
  2. **Monolithic Apps (Template 1):** Deployed directly as standalone Docker containers on the host Docker daemon (managed via Docker networks, Docker Compose, or systemd unit runners).
  3. **Microservices Apps (Template 2):** Deployed into the local K3s cluster via Argo CD GitOps synchronization.
- **External Dependencies:** GitHub (Version Control & GitHub Actions), Docker Hub (Container Registry).

---

### 2. Core Tooling & Functional Responsibilities
- **Developer Portal & Scaffolder:** Spotify Backstage (configured with plugins for Argo CD, Prometheus/Grafana, and GitHub).
- **Identity & SSO:** Keycloak (OIDC/OAuth2 identity provider managing single sign-on across Backstage, Argo CD, and Grafana).
- **Secrets Management:** HashiCorp Vault (centralized storage for GitHub tokens, Docker Hub credentials, database strings; runtime secret injection for containers and K3s pods).
- **Source Control & CI:** GitHub & GitHub Actions (evaluated with either a GitHub Self-Hosted Runner on the host or secure remote SSH/webhook delivery).
- **Container Registry:** Docker Hub.
- **Continuous Delivery:** Argo CD (GitOps controller running in K3s).
- **Observability:** Prometheus & Grafana (monitoring node resources, Docker daemon, K3s system components, and application endpoints).

---

### 3. Software Templates Specification (Backstage Scaffolder)

#### Template 1: Monolithic Application (Standalone Container Workflow)
- **User Inputs:** Service Name, Runtime (`Node.js`, `Java Spring Boot`, `Python`, etc.), Host Port Mapping, Resource Constraints, Environment Variables.
- **Automated Workflow:**
  1. Backstage Scaffolder initializes a **single GitHub repository** containing runtime boilerplate code, Dockerfile, and CI/CD pipelines.
  2. GitHub Actions Pipeline:
     - Triggers on push to `main`.
     - Compiles code, runs tests, and builds the container image.
     - Retrieves credentials securely from Vault to push the image to Docker Hub.
     - Deploys the application directly to the server's Docker host (pulls new image, handles zero-downtime rolling restart or port reassignment via Docker Compose/CLI, and connects to host reverse proxy).
  3. Registers the newly minted entity into the Backstage Software Catalog (`catalog-info.yaml`).

#### Template 2: Microservices Application (GitOps + K3s Workflow)
- **User Inputs:** Service Name, Runtime, Target Namespace, Ingress Subdomain, Resource Requests/Limits.
- **Automated Workflow:**
  1. Backstage Scaffolder provisions **two dedicated GitHub repositories**:
     - **Repo 1 (Application Codebase):** Business logic, unit tests, Dockerfile, and GitHub Actions CI.
     - **Repo 2 (GitOps Manifests):** Kubernetes declarative manifests (Kustomize or Helm charts) declaring Deployment, Service, Ingress (Traefik/Nginx), and Vault secret bindings.
  2. CI/CD & GitOps Flow:
     - On push to **Repo 1**, GitHub Actions builds and pushes the image to Docker Hub tagged with the Git commit SHA.
     - GitHub Actions automates a commit/pull request to **Repo 2 (GitOps repo)** updating the target image tag.
     - **Argo CD** detects changes in the GitOps repo and auto-syncs the state into the local K3s cluster.
  3. Backstage registers both the Software Catalog entity and the corresponding Argo CD Application CRD.

---

### 4. Future Extensibility Requirements
- **Database Provisioning:** Pluggable hooks to provision persistent databases (PostgreSQL, MySQL, Redis) via Kubernetes Operators (e.g., CloudNativePG) or standalone Docker containers paired with dynamic credentials from HashiCorp Vault.
- **MLOps Integration:** Architectural readiness to adopt MLOps workloads on K3s (e.g., MLflow tracking server, model registry, inference serving sidecars, and batch pipelines).

---

### 5. Expected Deliverables
Provide a structured, deep-dive architectural design covering:
1. **High-Level Single-Server Architecture & Traffic Routing:** Sơ đồ/Diagram (ASCII or structured markdown) detailing network topology, reverse proxy/ingress configuration (Traefik or Nginx), port allocation, and isolation between Platform services, Monolithic containers, and K3s Pods.
2. **Security & Deployment Mechanism:**
   - How GitHub Actions securely targets the host Docker environment for Monolithic containers (Self-hosted runner vs. SSH with Bastion key/Vault token).
   - OIDC integration flow from Keycloak to Backstage, Argo CD, and Grafana, plus Vault secret consumption.
3. **Scaffolder Template Manifests (`template.yaml`):**
   - Complete action pipeline definition for Template 1 (Single repo + Host container deploy).
   - Complete action pipeline definition for Template 2 (Two repos: Codebase + GitOps repository creation).
4. **GitOps Repository & Directory Layout:** Standardized directory structures for both GitHub repositories and host-level storage paths (`/opt/...`).
5. **Observability Strategy:** Prometheus configuration to scrape both K3s metrics and standalone Docker container metrics simultaneously on the same host.