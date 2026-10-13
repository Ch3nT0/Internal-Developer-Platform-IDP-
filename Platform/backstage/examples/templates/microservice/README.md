# Microservice software template

The wizard offers Node.js 22, Python 3.12 and Java 21. Each selection renders
exactly one application source root into `app/`. The shared `gitops/` root
contains a Kubernetes Deployment, Service and Kustomize entry point. Application
and GitOps repositories remain separate under the backend-configured central
GitHub owner.

All three samples listen on port 8080 and expose `GET /health`. Their Dockerfiles
run the sample tests during build. The application root has a structure-check
workflow; Docker Hub push and GitOps image update are planned for K03/K04 after
S02 secret provisioning. The GitOps manifest starts with a `:bootstrap` image
placeholder. K05 must not activate its Argo CD Application until the first CI
push replaces that image with a real SHA-tagged image.

Run the descriptor and three-runtime render checks from `Platform/backstage`:

```sh
node scripts/validate-microservice-template.mjs
```

Set `MICRO_RENDER_OUTPUT=/tmp/microservice-render` to keep rendered workspaces
for Docker and Kubernetes validation. The wizard still accepts an image
repository until the K03 backend contract for the fixed Docker Hub account is
implemented; do not treat this K01 skeleton as end-to-end deployment.
