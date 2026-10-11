# Reverse Proxy Baseline

The production host reverse proxy owns public ports 80 and 443. It routes to
Backstage, Keycloak, Grafana, Argo CD ingress, and approved monolithic
application upstreams.

The current repository does not yet include a production proxy implementation.
Before deployment, define:

- public domains and certificate issuance
- private upstream ports
- atomic monolithic upstream switching
- health checks and drain behavior
- access logging and TLS policy
- firewall rules that prevent bypassing the proxy
