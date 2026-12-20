# Public portal reverse proxy

The public portal is https://161.97.177.77. Caddy exposes ports 80/443 and
redirects HTTP to HTTPS. The IP certificate is issued by Let's Encrypt using
its shortlived profile and is automatically renewed; keep the caddy-data volume.

Enable the Compose `public` profile and set private environment values:

```dotenv
COMPOSE_PROFILES=public
PUBLIC_HOST=161.97.177.77
FRONTEND_URL=https://161.97.177.77
BACKEND_URL=https://161.97.177.77
KEYCLOAK_URL=https://161.97.177.77
PLATFORM_BIND_ADDRESS=127.0.0.1
```

Run `docker compose up -d --no-build keycloak backstage proxy`. The Keycloak
client callback must match `${FRONTEND_URL}/api/auth/oidc/handler/frame`, with
web origin `${FRONTEND_URL}`. Import applies only to fresh realms; update the
existing client using the private local Keycloak admin API when changing URLs.

Caddy routes `/realms/*` and `/resources/*` to Keycloak; all other requests go
to Backstage. Direct service ports retain their local/SSH-forwarded bindings. Public tool
access uses the dedicated routes below.
Opening the portal does not grant a catalog identity or enable self-registration.

Public deployment verification uses browser E2E against the HTTPS IP address,
checks the trusted certificate and HTTP redirect, and confirms login/logout and
rejection of an unmapped account. Future production domain/TLS or additional
application routes must be configured explicitly.

References: [Caddy TLS configuration](https://caddyserver.com/docs/caddyfile/directives/tls),
[Let's Encrypt IP certificates](https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability).

## Public tool endpoints

| App | URL | Login |
| --- | --- | --- |
| Keycloak Admin | https://keycloak.161.97.177.77.nip.io/admin/master/console/ | `KEYCLOAK_ADMIN_USER/PASSWORD` |
| Vault | https://vault.161.97.177.77.nip.io/ui/ | Existing Vault token/auth method |
| Grafana | https://grafana.161.97.177.77.nip.io | `GRAFANA_ADMIN_USER/PASSWORD` |
| Argo CD | https://argocd.161.97.177.77.nip.io | admin; private `.secrets/argocd-admin-password` |
| Prometheus | https://prometheus.161.97.177.77.nip.io | `MONITORING_USER/PASSWORD` |
| Alertmanager | https://alertmanager.161.97.177.77.nip.io | `MONITORING_USER/PASSWORD` |

Credentials are in ignored `.env` and `.secrets` files. Vault recovery/root-token
material is in `.secrets/vault-init.json`; use an appropriately scoped operator
token for routine access. Vault stays initialized/unsealed through this proxy
change. Each nip.io hostname has its own trusted, automatically renewed certificate.
The upstream Argo CD hop uses the cluster-local certificate on a private Docker
network; the public certificate is verified normally by browsers.

Keycloak Admin now has a dedicated public hostname; the portal's OIDC issuer and
callback retain the existing HTTPS IP URL. Grafana root URL matches its public
hostname. Public Prometheus and Alertmanager requests require HTTP Basic auth at
Caddy; internal scrape/service traffic bypasses the proxy. The exporter ports,
PostgreSQL and Kubernetes API remain private. Set a nonempty bcrypt
`MONITORING_PASSWORD_HASH` before enabling the public profile.

## Application routes

| Path on `PUBLIC_HOST` | Upstream |
| --- | --- |
| `/apps/<app>/<service>/` | k3s Traefik (`k3s:30081`), public Microservice services |
| `/mono/<app>/` | `mono-<app>:8080` over the `mono-apps` network, Monolithic apps (prefix stripped, `X-Forwarded-Prefix` set) |

Backstage writes both URLs into each component's Links card as `Open application` / `Open <service> service`.
