# Keycloak login for Backstage

Open `https://161.97.177.77` (current public deployment), choose **Keycloak**, and sign in with the account
in the **backstage** realm. The initial username is the value of
`KEYCLOAK_BACKSTAGE_USER` (default `backstage-admin`); its password is
`KEYCLOAK_BACKSTAGE_PASSWORD` in the ignored private `Platform/.env`.
The master-realm Keycloak administration account is a different account.

## Configuration

- Backend provider ID: `oidc`, registered by the OIDC provider module.
- Frontend: New Frontend System module containing an OIDC ApiBlueprint and
  a single Keycloak SignInPageBlueprint; no guest provider.
- Client: confidential `backstage`, authorization-code flow, callback
  `${FRONTEND_URL}/api/auth/oidc/handler/frame`.
- Browser issuer/login URL: `${KEYCLOAK_URL}/realms/backstage`.
- Container metadata URL: `http://oidc-metadata:8080/realms/backstage/.well-known/openid-configuration`.
- Keycloak backchannel resolution is enabled so token, userinfo, and JWKS
  requests use the internal container URL while browser login uses localhost.
  The private metadata adapter also routes refresh-token revocation to Keycloak
  internally, preserving all other discovery fields and publishing no host port.
- `AUTH_OIDC_CLIENT_SECRET` is populated from the private
  `KEYCLOAK_BACKSTAGE_CLIENT_SECRET`; `AUTH_SESSION_SECRET` is a stable private
  session secret. Neither is sent to the frontend.

For local frontend development, start Keycloak with Compose, then export the
private platform file and map its client-secret name:

```sh
docker compose stop backstage
cd backstage
set -a
. ../.env
set +a
export AUTH_OIDC_CLIENT_ID=backstage
export AUTH_OIDC_CLIENT_SECRET="$KEYCLOAK_BACKSTAGE_CLIENT_SECRET"
env -u GITHUB_TOKEN yarn start
```

Compose uses the production auth environment and persistent PostgreSQL. Local
`yarn start` uses the development auth environment and in-memory SQLite.

## Identity and access

The `emailMatchingUserEntityProfileEmail` resolver requires a matching catalog
User entity. The initial mapping is verified Keycloak email `backstage@local.test`
to `user:default/backstage-admin`, a member of `group:default/backstage-users`.
To enroll another developer, create the account in the backstage realm and add a
catalog User with the corresponding trusted email and an appropriate team.
Self-registration is disabled. A Keycloak user without a matching catalog entity
cannot sign in to Backstage; no non-catalog identity fallback is enabled.

Legacy guest catalog entities remain for starter example ownership. They do not
allow guest sign-in. Task creation denies anonymous users and
guest identities in any namespace, including tokens issued before the provider migration.
Other permission decisions retain the starter behavior; a complete production
policy is still a separate O02 task. Portal identity is separate from centrally
managed GitHub publishing credentials.

Sign out using the account menu in Settings. Backstage sign-out clears its local
session; browser SSO behavior is recorded in the validation results below.

## Browser regression

```sh
cd backstage
CI=true PLAYWRIGHT_URL=https://161.97.177.77 yarn test:e2e --project=app --reporter=list --retries=0
```

The positive test reads `KEYCLOAK_BACKSTAGE_USER/PASSWORD` from private env inputs
or `Platform/.env`. The negative test currently uses the ignored, mode-600
`Platform/.secrets/keycloak-unknown-user.json` fixture for a realm account that
has no catalog entity. It is reserved for auth regression and cannot sign in
to the portal. Screenshots, traces, and video are disabled for these auth tests.
No repository is published by the tests.

Validated against the running Compose stack on 2026-10-12: both browser tests
passed (20.4s), covering real login, catalog, template wizard, logout back to the
Keycloak sign-in page, and rejection of an unmapped realm account. Anonymous task
creation returns 401; the removed guest provider returns 404; a still-valid legacy
`user:development/guest` token was denied task creation with 403. Four permission
policy tests and TypeScript checks passed. Client/session secrets were absent from
served frontend content and backend logs.

Portal sign-out revokes its refresh token and returns to the sign-in page. It does
not end the realm-wide browser SSO session; a subsequent sign-in may reuse it.
