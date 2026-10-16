# 🚀 Internal Developer Platform (IDP) - Project Context & Architecture

This document serves as the absolute source of truth and context injection for any AI Agent working on this repository. Read this context fully before generating code, structural changes, or pipeline templates.

---

## 1. 🚨 Critical Project Constraints (DO NOT VIOLATE)
*   **Package Manager:** The repository has been explicitly downgraded to **Yarn Classic (1.22.x)** due to Backstage core templates compatibility issues with Yarn v4 PnP. 
    *   *Do NOT generate or suggest using Yarn Berry, Yarn v3/v4 configurations (`.yarnrc.yml`), or PnP features.*
    *   *Ensure the `"packageManager"` field inside any `package.json` does not point to Yarn v4, or remove it entirely to prevent Corepack execution traps.*
*   **Frontend System:** This project utilizes the **Backstage New Frontend System (Declarative Integration / Modules)**.
    *   *Do NOT instruct the user to find or edit legacy structures like `packages/app/src/components/catalog/EntityPage.tsx`.*
    *   *All feature discovery and plugin additions happen declaratively by passing plugins (e.g., extensions/modules with `/alpha` suffix) into the `features` array of `createApp` inside `packages/app/src/App.tsx`.*

---

## 2. 🎯 Core Business Intent
The goal of this platform is to serve as an **Internal Developer Portal (IDP)** allowing internal developers to spin up applications instantly via software templates.
*   **Central GitHub Ownership:** All generated repositories MUST belong to one configured, centrally managed GitHub account for internal source-code maintenance. The IDP backend uses that account’s authorized integration credentials to publish repositories. Developers do not provide personal publishing tokens or choose another repository owner.
*   **Identity and Audit:** Developer sign-in identifies who requested an application and its catalog owner/team. Portal identity is separate from the central GitHub publishing account. Record the initiating user in the scaffolder audit trail; never share the central account password with developers.

---

## 3. 🛠️ Architecture & Pipeline Blueprints

**Hosting constraint:** Self-host the portal, deployment targets, and observability on this existing server. GitHub hosts source/CI and Docker Hub hosts images. No AWS services or credentials are required. Docker workloads and K3s workloads share the host but remain separate deployment paths; plan ports, ingress, storage, and resources accordingly.

AI Agents generating templates (`Software Templates` via Backstage Scaffolder) must strictly implement one of the two distinct strategies outlined below:

### 📦 Blueprint A: Monolithic Template
*   **Target Topology:** Docker containers on this existing server; no cloud compute provisioning.
*   **Repository Footprint:** Creates exactly **one (1) GitHub Repository** containing both the application source code and the CI/CD workflow file.
*   **CI/CD Pipeline Sequence (GitHub Actions):**
    1.  **Trigger:** Code pushed to the primary branch.
    2.  **Pull:** Checkout code into the runner.
    3.  **Build:** Build and tag the Docker Image.
    4.  **Publish:** Push the container image to **Docker Hub**.
    5.  **Deploy (CD):** Use an SSH action to connect securely into the target server, issue a `docker pull` from Docker Hub, terminate the obsolete container, and bring up the updated container instantly.
*   **Agent Note:** Scaffolder workflows must automate injecting required Secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `SSH_PRIVATE_KEY`, etc.) directly into the newly created GitHub repository secrets storage using the GitHub API provider actions.

### 🌐 Blueprint B: Microservice Template
*   **Target Topology:** A self-hosted **K3s** Kubernetes cluster on this server, managed via GitOps with ArgoCD.
*   **Repository Footprint (ADR 0004, accepted 2026-10-13):** Creates **one app repository per application**, with one or more `services/<service>` runtimes. A single centrally managed **shared GitOps repository** contains `apps/<app>` for all applications. Each app has its own namespace and Argo CD Application. See [ADR 0004](Platform/adr/0004-shared-gitops-multiservice-apps.md).
*   **CI/CD Pipeline Sequence (GitHub Actions + ArgoCD):**
    1.  **Trigger:** Developer merges code into `app-repo`.
    2.  **Build & Publish:** Runner pulls code, builds the Docker image, and pushes it directly to **Docker Hub**.
    3.  **State Manifest Mutation:** The workflow authenticates with GitHub Actions OIDC to the central backend updater. The updater validates app/service identity and changes only its mapped image field in the shared GitOps repository. The GitOps write credential stays in the backend.
    4.  **Deployment (CD):** **ArgoCD** running actively inside the Kubernetes cluster detects the state change (Out of Sync) on the `gitops-repo`, automatically pulls down the latest image from Docker Hub, and safely synchronizes the deployment.

---

## 4. 🗂️ Key Component Paths for reference
*   `app-config.yaml`: Root configuration file for the selected developer sign-in provider and central GitHub integration. Verify configuration keys against installed Backstage versions. GitHub OAuth is optional for developer sign-in and is separate from central publishing credentials.
*   `packages/app/src/App.tsx`: App instantiation file where alpha modules and the `signInPage` configurations are registered.
*   `plugins/scaffolder-backend/`: (If customized) containing local execution actions. Templates are defined under your catalog location root.

---

## 🤖 Instructions for AI Agent Assistance
1.  When writing Software Templates (`kind: Template`), ensure you use the `publish:github` action.
2.  Use backend-managed GitHub integration credentials for the fixed central account. Load credentials from environment variables or a secret store; never hardcode them in source, templates, or frontend code. Enforce the configured repository owner and portal authorization in backend execution, including direct task submissions.
3.  Always adhere to short, clean, scannable structures and use Yarn Classic monorepo scope commands (`yarn --cwd packages/<package> add <dep>`) for software expansion task requests.
