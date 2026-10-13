# Microservice template validation

S01 publication and K01 runtime evidence are recorded under
[`Plan/Manh/evidence`](../../../../../Plan/Manh/evidence/). Run the local
descriptor/render validator from `Platform/backstage`:

```sh
node scripts/validate-microservice-template.mjs
```

The validator invokes the installed Backstage descriptor validator and
`fetch:template` action for Node.js, Python and Java. It checks invalid wizard
inputs, app/GitOps file separation, catalog ownership, Deployment/Service
selectors and ports, probes, resources, and the single bootstrap image field.
Rendered workspaces can be retained with `MICRO_RENDER_OUTPUT` for container
builds and `kubectl kustomize` validation.
