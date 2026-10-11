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
*   **User Ownership Integration:** When a developer chooses a template, Backstage MUST utilize **GitHub OAuth System Tokens** belonging to that specific logged-in user. The platform must authenticate the user via GitHub OAuth App, harvest their temporary token, and publish the generated code directly to the **user's personal GitHub account**.

---

## 3. 🛠️ Architecture & Pipeline Blueprints

AI Agents generating templates (`Software Templates` via Backstage Scaffolder) must strictly implement one of the two distinct strategies outlined below:

### 📦 Blueprint A: Monolithic Template
*   **Target Topology:** Single VM / VPS / AWS EC2 instance.
*   **Repository Footprint:** Creates exactly **one (1) GitHub Repository** containing both the application source code and the CI/CD workflow file.
*   **CI/CD Pipeline Sequence (GitHub Actions):**
    1.  **Trigger:** Code pushed to the primary branch.
    2.  **Pull:** Checkout code into the runner.
    3.  **Build:** Build and tag the Docker Image.
    4.  **Publish:** Push the container image to **AWS ECR (Amazon Elastic Container Registry)**.
    5.  **Deploy (CD):** Use an SSH action to connect securely into the target server, issue a `docker pull` from AWS ECR, terminate the obsolete container, and bring up the updated container instantly.
*   **Agent Note:** Scaffolder workflows must automate injecting required Secrets (`AWS_ACCESS_KEY_ID`, `SSH_PRIVATE_KEY`, etc.) directly into the newly created GitHub repository secrets storage using the GitHub API provider actions.

### 🌐 Blueprint B: Microservice Template
*   **Target Topology:** Kubernetes (K8s) Cluster managed via GitOps.
*   **Repository Footprint:** Creates exactly **two (2) separate GitHub Repositories**:
    1.  `app-repo`: Contains application logic, source code, and application CI workflow.
    2.  `gitops-repo`: Contains Kubernetes Manifest files (Kustomize/Helm/Raw YAMLs) mapping the desired state.
*   **CI/CD Pipeline Sequence (GitHub Actions + ArgoCD):**
    1.  **Trigger:** Developer merges code into `app-repo`.
    2.  **Build & Publish:** Runner pulls code, builds the Docker image, and pushes it directly to **Docker Hub**.
    3.  **State Manifest Mutation:** The workflow utilizes a repository dispatch/token to check out the separate `gitops-repo`, modifies the image tag value inside the deployment manifest to match the newly built image version, and commits/pushes the changes back to `gitops-repo`.
    4.  **Deployment (CD):** **ArgoCD** running actively inside the Kubernetes cluster detects the state change (Out of Sync) on the `gitops-repo`, automatically pulls down the latest image from Docker Hub, and safely synchronizes the deployment.

---

## 4. 🗂️ Key Component Paths for reference
*   `app-config.yaml`: Root configuration file containing `auth.providers.github` and `scaffolder.defaultAuthoritativeProvider: github`.
*   `packages/app/src/App.tsx`: App instantiation file where alpha modules and the `signInPage` configurations are registered.
*   `plugins/scaffolder-backend/`: (If customized) containing local execution actions. Templates are defined under your catalog location root.

---

## 🤖 Instructions for AI Agent Assistance
1.  When writing Software Templates (`kind: Template`), ensure you use the `publish:github` action.
2.  Do not map hardcoded system administration tokens for repository creation. Instead, utilize dynamically parsed author inputs via user authentication contexts (`${user:info/github-username}`).
3.  Always adhere to short, clean, scannable structures and use Yarn Classic monorepo scope commands (`yarn --cwd packages/<package> add <dep>`) for software expansion task requests.