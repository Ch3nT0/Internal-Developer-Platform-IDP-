# ADR 0001: Authenticate Backstage developers with Keycloak OIDC

- Status: Accepted
- Date: 2026-10-12
- Related task: A01

## Context

The local Backstage foundation used guest sign-in. Starting Keycloak alongside
the portal did not connect developer authentication. Developers need individual
catalog identities while publishing credentials remain centrally managed.
The platform runs on one server through Docker Compose, with browser access over
forwarded localhost ports.

## Decision

Use the Keycloak `backstage` realm and confidential `backstage` OIDC client with
authorization-code flow. Register the Backstage OIDC backend module and a New
Frontend System sign-in module using ApiBlueprint and SignInPageBlueprint.
Remove the guest authentication provider.

Resolve identities with `emailMatchingUserEntityProfileEmail`. A realm account
must match a catalog User email; unknown identities are rejected without a
non-catalog fallback. The initial account maps to `user:default/backstage-admin`
and `group:default/backstage-users`. Developer authentication does not select
the GitHub repository owner or supply publishing credentials.

Keep client and session secrets server-side in ignored private environment
inputs. Use a stable session secret and persistent PostgreSQL for Compose.
The callback is `http://localhost:7007/api/auth/oidc/handler/frame`; browser
authentication uses `http://localhost:8081/realms/backstage`.

Enable Keycloak dynamic backchannel resolution for internal token, userinfo,
and JWKS requests. Keycloak 26.3.3 still advertises a public localhost revocation
endpoint, which is unreachable from the Backstage container. Use a private
discovery adapter that changes only the revocation endpoint origin to
`http://keycloak:8080`. It handles no credentials and exposes no host port.
Mount the Compose authentication configuration read-only.

Replace the starter allow-all permission module with a focused policy that denies
task creation for missing identities and legacy guest identities in any namespace.
Other permission decisions retain the starter behavior pending the complete O02
authorization policy.

## Alternatives considered

- Guest sign-in: useful for the initial foundation, but cannot identify authorized
  developers or support individual accountability.
- GitHub OAuth: supported, but Keycloak is the selected internal identity provider;
  GitHub integration credentials serve a separate publishing purpose.
- Public Keycloak endpoints for all container requests: localhost resolves to the
  container itself. Internal backchannel endpoints preserve the forwarded browser
  addresses without exposing services publicly.

## Consequences

Keycloak must be available to sign in, and new developers need both a realm
account and a matching trusted catalog identity. Portal logout revokes its refresh
token and returns to the sign-in page; it does not terminate the realm-wide browser
SSO session. The adapter adds a small internal service and must be reassessed when
upgrading Keycloak. Changing public URLs requires updating issuer, callback, and
client configuration together.

This decision configures Backstage login. Grafana/Argo CD SSO, complete ownership
and audit mapping, production TLS, Vault consumers, and full authorization remain
separate tasks.

## Validation

Two browser tests passed against the running Compose stack: real login, catalog
and template navigation, logout, and rejection of an unmapped realm account.
Anonymous task creation returned 401, the removed guest provider returned 404,
and a valid legacy guest token was denied task creation with 403. Four permission
policy tests and TypeScript checks passed. Runtime checks confirmed the adapter
preserves all discovery fields except revocation origin, and private auth secrets
were absent from served frontend HTML and backend logs.

See [login and enrollment](../KEYCLOAK_LOGIN.md) and
[runtime validation](../VALIDATION.md).
