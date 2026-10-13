# Microservice template validation

K01B evidence is in [`Plan/Manh/evidence/K01B.md`](../../../../../Plan/Manh/evidence/K01B.md).
From `Platform/backstage`, run:

```sh
node scripts/validate-microservice-template.mjs
yarn tsc --noEmit
yarn workspace backend test --watch=false --runInBand scaffolderMicroserviceApp.test.ts scaffolderMicroserviceGitops.test.ts scaffolderSharedGitops.test.ts
```

The descriptor validator checks the wizard schema, action wiring, exact
one-repository publish count, shared-path action ordering and required task
outputs. Backend tests validate nonempty/unique service lists,
unsafe names and paths, collisions, per-service GitOps manifests and a real
`fetch:template` render of two apps. Set `MICRO_RENDER_OUTPUT` to an empty
directory before the app test to retain rendered workspaces for Docker builds
and `kubectl kustomize` checks. The generated `:bootstrap` image is not a
published image; K03/K04 must replace it before K05 enables Argo CD.

K02 also has [live evidence](../../../../../Plan/Manh/evidence/K02.md): one
private app repository, one path in the private shared GitOps repository,
catalog registration and an identical retry returning `already-reserved`.
S02 secret provisioning and image deployment remain later work.
