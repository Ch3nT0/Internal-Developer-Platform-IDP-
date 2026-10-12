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
to Backstage. The Keycloak admin API and console remain accessible through the
local/SSH-forwarded 8081 port. Other platform tools keep their loopback bindings.
Opening the portal does not grant a catalog identity or enable self-registration.

Public deployment verification uses browser E2E against the HTTPS IP address,
checks the trusted certificate and HTTP redirect, and confirms login/logout and
rejection of an unmapped account. Future production domain/TLS or additional
application routes must be configured explicitly.

References: [Caddy TLS configuration](https://caddyserver.com/docs/caddyfile/directives/tls),
[Let's Encrypt IP certificates](https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability).
