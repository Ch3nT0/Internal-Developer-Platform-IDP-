# Alerting Baseline

Initial alerting uses Prometheus alert rules and Alertmanager. Grafana dashboards
may visualize status, but Grafana managed alerting is not the first notification
engine. This avoids duplicate notifications while the platform is still small.

## Delivery

Alertmanager sends notifications to an operator-owned destination such as email
or an approved chat channel. Notification credentials must be provided from
Vault or host secrets and must not be committed to Git.

`alertmanager.yml` currently contains an `operator-placeholder` receiver so the
service can start without committed credentials. Replace it during host
provisioning with a real receiver backed by secret material outside Git.

## Required Routing Behavior

- route by severity
- group related alerts
- deduplicate repeated notifications
- support maintenance silences
- send resolved notifications
- include runbook links and owner labels

## Host Failure Limitation

Host-local alerting cannot reliably notify operators after total host failure.
External availability monitoring is a separate dependency for production claims.

## Acceptance Evidence Required

- Synthetic application failure reaches the intended operator destination.
- Recovery sends the expected resolved notification.
- Duplicate alerts are grouped.
- Maintenance silences suppress expected notifications.
