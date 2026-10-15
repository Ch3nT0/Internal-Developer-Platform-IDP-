# Compose runtime validation

Validated on 2026-10-12 on this server. Stack is running; named volumes preserve
its database, Vault, Grafana, monitoring, and Kubernetes state.

## Build and portal

- Docker Engine 29.9.0 and Compose 5.6.0 were installed and `hello-world` passed.
- Backstage image built from source with the multi-stage Dockerfile, Node
  22.23.3, Yarn Classic 1.22.22, TypeScript, backend and bundled frontend.
  It runs as `node`; the build does not require host build artifacts, and private env files are excluded from the build context.
- Built image ID: `sha256:04eeadf0f9b863c91e16ee8b388499f02ead7a964a9443ce1d807d64af7952bf`.
  Local Compose tag: `doan-idp-backstage:latest`.
- Backstage container is healthy. `/.backstage/health/v1/readiness` returns
  HTTP 200 with JSON `status: ok` on port 7007.
- Independent portal browser check passed against the container:

```sh
CI=true PLAYWRIGHT_URL=http://localhost:7007 yarn --cwd backstage test:e2e --project=app --reporter=list --retries=0
```

Initial foundation result (before the OIDC migration): one test passed (16.1s). It covered guest login, catalog content,
entity detail, template discovery, and the wizard through Repository Location.
No scaffolder task or GitHub repository was published.

- PostgreSQL is healthy. Backstage uses its dedicated database with 13 plugin
  schemas; Keycloak uses a separate database/role.
- `scripts/validate-local.sh` passed Compose syntax, monitoring YAML, shell
  syntax, and TypeScript. Prometheus `promtool check config` (including alert
  rules) and Alertmanager `amtool check-config` also passed.

## Supporting services

| Check | Observed result |
| --- | --- |
| Keycloak realm OIDC discovery | HTTP 200; imported backstage realm |
| Keycloak admin login | Successful token response; token not printed |
| Grafana health and admin login | Database ok; authenticated admin response |
| Prometheus and Alertmanager readiness | HTTP 200 |
| Prometheus targets | All 5 up: prometheus, keycloak, vault, node-exporter, cadvisor |
| Vault health | HTTP 200; initialized and unsealed |
| Vault persistence | Recreated container remained initialized and sealed; unsealed with 2 stored shares; audit configuration persisted |
| K3s | Single node Ready, v1.37.1+k3s1 |
| Argo CD | All 7 pods Ready, HTTPS port 8082 returns 200, admin login passed |
| Argo bootstrap | Exit 0; restricted demo AppProject exists |

## Operational notes

Host bindings are loopback by default; see README for SSH forwarding. Credentials
are in ignored mode-600 `.env` and `.secrets` files, never in this report. Vault
requires manual unseal after restart and recovery material needs private backup.
Argo CD is installed in K3s, not a separate Compose server container; its one-shot
bootstrap exiting successfully is expected.

The initial Argo CRD installation required server-side apply to avoid oversized
last-applied annotations. Bootstrap retries own the pinned installation manifest,
use a bounded cluster wait, and wait for actual pod readiness. Vault's entrypoint
loads its configuration directory once, and its CLI is configured for local HTTP.

Backstage now uses Keycloak OIDC; see the current authentication validation below.
Vault credential consumers are not wired into it. Central GitHub credentials, complete deployment templates,
an Argo GitOps Application/repository, external TLS, and permission hardening are
later tasks. The existing entity page layout was left unchanged as requested.
These runtime checks do not complete the end-to-end deployment tasks in TASKS.md.

Local logs: `/tmp/doan-backstage-compose-build.log`,
`/tmp/doan-compose-root-e2e.log`, `/tmp/doan-compose-root-validation.log`,
`/tmp/doan-promtool.log`, and `/tmp/doan-amtool.log`.

## Current Keycloak authentication validation

The rebuilt Backstage image and private OIDC metadata adapter are running healthy.
The adapter preserves discovery metadata except the revocation endpoint origin,
which uses the internal Keycloak address so container logout can revoke tokens.
The Compose configuration is mounted read-only for runtime auth settings.

Two Chromium tests passed (20.4s) against localhost:7007: real realm login, catalog
and entity details, template wizard, logout returning to sign-in, and rejection of
a realm account with no catalog User. Anonymous task creation returned 401; the
guest provider returned 404; a valid legacy development guest token was denied
with 403. Four permission policy unit tests and TypeScript passed.
Private client/session secret values were checked absent from frontend content and
backend logs. No GitHub repository was published. Full authorization/ownership and
realm-wide SSO logout are beyond this focused portal authentication change.

Current browser log: `/tmp/doan-keycloak-complete-e2e.log`.

## Public HTTPS portal

On 2026-10-12, https://161.97.177.77 returned HTTP 200 with a trusted
Let's Encrypt IP certificate. HTTP redirects to HTTPS (308). Caddy listens on
public 80/443; other tool ports stay loopback. ACME validation succeeded from
external CA validators. Two browser tests passed against the HTTPS IP (21.3s),
including login, catalog/template navigation, logout and unmapped-user rejection.
The persistent Keycloak client callback/web origin now match the public URL.
Metadata health checks require successful upstream discovery before reporting
ready, preventing auth initialization before the restarted realm is available.
Browser log: `/tmp/doan-public-final-e2e.log`.

## Public tool routes — 2026-10-12

All six nip.io tool hostnames have trusted HTTPS certificates through Caddy.
Vault UI, Grafana login, Argo CD UI and Keycloak console returned HTTP 200.
The public Keycloak master console loaded after real admin login. Grafana's
public authenticated `/api/user` identified its admin, and Argo CD's public
session endpoint issued an admin session without logging the token. Vault's
public health check remained initialized and unsealed. Prometheus and Alertmanager
returned 401 without proxy credentials and 200 on their readiness endpoints with
private monitoring credentials. Backstage login/logout and unmapped-identity
rejection passed again: 2 browser tests (41.4s).

Keycloak restarted while applying its admin hostname, briefly returning 502
until initialization completed. A browser run during this restart failed; the
reported passing run used the ready service. Native tool accounts remain separate
from Backstage OIDC. Direct service ports and the Kubernetes API stay loopback.
Private credentials are excluded from source and this report.

## Microservice S01 publication — 2026-10-13

The installed Backstage descriptor validator and `fetch:template` action passed
the Microservice template checks, including seven invalid inputs and isolated
application/GitOps file lists. A public HTTPS browser test reached Review with
Keycloak authentication and catalog-backed ownership.

Live task `d101004b-1a4b-443e-961b-0deb0752e7e8` completed. GitHub API checks
confirmed private repositories
[`s01micro-mv637kae`](https://github.com/Ch3nT0/s01micro-mv637kae) and
[`s01micro-mv637kae-gitops`](https://github.com/Ch3nT0/s01micro-mv637kae-gitops)
on `main`, with the structure-check workflow only in the application repository.
Backstage catalog registered `component:default/s01micro-mv637kae` with owner
`group:default/backstage-users`. The backend actor and target guards passed 27
unit tests and TypeScript validation. See [S01 evidence](../Plan/Manh/evidence/S01-MICRO.md).

Post-deploy browser verification passed the Microservice and unmapped-user
cases. The Keycloak journey initially failed because its catalog fixture was
hidden by the new default `Owned` filter; after selecting `All` explicitly,
the targeted rerun passed. The GitHub token value was absent from publication
runtime logs.

The S01 publication test does not attest Docker Hub image CI, Kubernetes
deployment, Actions secret provisioning, or the remaining A03/A04 failure matrix.

## K01 Microservice runtime skeletons — 2026-10-13

The Microservice wizard now offers Node.js, Python and Java. Actual Backstage
`fetch:template` rendering produced one runtime's app files and a separate
GitOps root for each choice. All three Docker builds ran their sample tests;
each container returned HTTP 200 from `/health`. K3s `kubectl kustomize` and
`kubectl apply --dry-run=client --validate=true` accepted the rendered Service
and Deployment. The public HTTPS wizard selected Python and reached Review
(1 browser test passed). Details: [K01 evidence](../Plan/Manh/evidence/K01.md).

The GitOps image is a bootstrap placeholder. Docker Hub push, GitOps commits
and Argo CD auto-sync have not run; they remain K03–K05.
