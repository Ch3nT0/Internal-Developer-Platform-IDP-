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
