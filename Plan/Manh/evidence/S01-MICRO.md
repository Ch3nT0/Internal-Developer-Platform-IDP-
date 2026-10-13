# S01-MICRO evidence — 2026-10-13

## Local descriptor and render validation

Run from `Platform/backstage`:

```text
$ node scripts/validate-microservice-template.mjs
descriptor: templateEntityV1beta3Validator passed
valid input: accepted (orders-api)
invalid inputs: rejected (7 cases)
app files: .github/workflows/structure-check.yaml, .template-root, README.md, catalog-info.yaml
gitops files: .template-root, README.md, catalog-info.yaml
fetch:template root isolation and ownership metadata: passed
```

The validator uses the installed `templateEntityV1beta3Validator` and
`createFetchTemplateAction`, rather than a substitute renderer. Invalid cases
cover the service name, catalog Group owner reference, Docker Hub image name,
`demo-*` namespace boundary, supported environment, HTTPS Argo CD URL, and an
attempted GitHub-owner input. YAML-significant description text renders as a
single description value and cannot replace generated ownership metadata.

The application and GitOps targets both call `portal:github:repo-target` with
the selected `catalogOwner`. That backend action validates group membership and
returns the fixed central repository owner. The wizard exposes no repository URL,
GitHub owner, or credential input.

## Focused portal wizard validation

```text
$ CI=true PLAYWRIGHT_URL=https://161.97.177.77 yarn test:e2e \
    --project=app --reporter=list --retries=0 --grep 'Microservice template'
1 passed (34.7s; test body 30.0s)
```

The test discovers the template, rejects an invalid service name, rejects a
namespace outside `demo-*`, selects catalog-backed owner and system entities, and
reaches Review with valid sample data. It does not execute Create.

## Live publication and catalog registration

The operator configured private `GITHUB_CENTRAL_OWNER=Ch3nT0` and a GitHub
integration token with `repo` and `workflow` scope. A Keycloak-authenticated
`user:default/backstage-admin` selected `group:default/backstage-users` and ran
the wizard through Create. Task
[`d101004b-1a4b-443e-961b-0deb0752e7e8`](https://161.97.177.77/create/tasks/d101004b-1a4b-443e-961b-0deb0752e7e8)
completed on 2026-10-13. The backend recorded the actor, group, task ID and
fixed central owner for both guarded publish steps.

GitHub API verification found the expected private repositories on `main`:

- [Application](https://github.com/Ch3nT0/s01micro-mv637kae): `.github/workflows/structure-check.yaml`, `.template-root`, `README.md`, `catalog-info.yaml`.
- [GitOps](https://github.com/Ch3nT0/s01micro-mv637kae-gitops): `.template-root`, `README.md`, `catalog-info.yaml`.

The PostgreSQL scaffolder task status was `completed`, and its final events
showed successful `catalog:register`. The catalog contained
`component:default/s01micro-mv637kae` with owner
`group:default/backstage-users`. No developer GitHub credential was supplied.
The structure-check workflow proves workflow-file publication; image CI, image
push, manifests and deployment belong to later tasks.

After deployment, the full three-test browser run passed the Microservice
wizard and unmapped-user cases. Its existing Keycloak journey test initially
failed because the newly created component made the catalog default to the
`Owned` filter, hiding `example-website`. The test now selects `All` explicitly;
the targeted rerun passed (1 test, 42.1s). The GitHub token value was absent
from Backstage runtime logs for the publication interval.
