# Alloy

Collects logs and metrics for the monitoring stack. Replaces Promtail.

| Container | Role |
|---|---|
| `GrafanaAlloy` | Ships Docker, syslog and Traefik access logs to Loki; scrapes metrics and remote-writes them to Prometheus |
| `node-exporter` | Host metrics (CPU, memory, disks, network). Host network so interface stats are the host's |
| `cadvisor` | Per-container CPU, memory, network and I/O |

Scrape targets and log sources live in [config.alloy](config.alloy), so they're versioned here instead of only on the server.

## Deploy

1. Sync the configs (see [../README.md](../README.md#config-files)) and create `${OBSERVABILITY_PATH}/alloy/data`.
2. Redeploy the `monitoring-prometheus` stack. It needs `--web.enable-remote-write-receiver`.
3. Stop and delete the `monitoring-promtail` stack in Portainer.
4. Deploy the `monitoring-alloy` stack. It needs `TZ`, `DOMAIN`, `OBSERVABILITY_PATH` and `APPDATA_PATH`.
5. Check `https://alloy.${DOMAIN}`: every component should be healthy.

Port `9100` must be free on the host. Remove Unraid's Prometheus Node Exporter plugin first if it is installed; it binds the same port and exports the same metrics.

## Traefik metrics

Traefik reads its static config from `${APPDATA_PATH}/traefik/traefik.yml`, which isn't in git. Add this there and restart Traefik:

```yaml
log:
  level: INFO

metrics:
  prometheus:
    addEntryPointsLabels: true
    addRoutersLabels: true
    addServicesLabels: true
```

Metrics are served on the existing `traefik` entrypoint (`:8080/metrics`), which Alloy scrapes. When a static config file is present, Traefik ignores the `command:` flags in the compose file. So `--log.level=DEBUG` there has no effect, and the level is whatever `traefik.yml` says.

## Other hosts: mc-server

The Minecraft box (`mc-server`, 10.10.1.17) isn't on Unraid, so it runs its own node-exporter and cAdvisor. The
compose file is in `~/monitoring` on that box, using the same images and flags as this stack, with ports 9100 and
8080 open on the LAN. Alloy scrapes both from here under the same `node-exporter` and `cadvisor` job names. It
sends them through a second remote-write, `mc_server`, which labels them `host="mc-server"`. Every
alert in `prometheus/rules/host.yml` and `containers.yml` therefore covers that box too, and so does
`TargetDown` (`up == 0`) if it goes offline.

Only metrics are collected. Logs from mc-server don't go to Loki.

To check it after a config sync and reload, query Prometheus for `up{host="mc-server"}`. It should return two
series (`node-exporter` and `cadvisor`), both at 1.

## Labels

| Source | Labels |
|---|---|
| Docker logs | `job="docker"`, `container`, `compose_project`, `compose_service`, `stream`, `level` (when detected) |
| Files | `job="syslog"`, `job="traefik-access"` |
| Everything from Unraid | `host="JP-Dell"` |
| mc-server metrics | `host="mc-server"`, `instance="mc-server"` |

Grafana dashboards that filtered on Promtail's labels may need their queries updated.

Suggested dashboards: **Node Exporter Full** (1860) and **cAdvisor exporter** (14282).

## Reload after config changes

```bash
curl -X POST http://GrafanaAlloy:12345/-/reload   # from a container on monitoring_net
```
