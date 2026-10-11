# GitOps Bootstrap

This directory is reserved for platform-controlled Argo CD bootstrap state.
Developer-generated microservice GitOps repositories must not contain cluster
bootstrap privileges.

Initial deliverables still required:

- Argo CD installation manifest or chart pin
- AppProject definitions for generated applications
- repository credentials strategy
- namespace and resource budget policy
- Vault runtime secret integration choice
