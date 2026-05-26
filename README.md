# Homelab Monitoring Stack

Personal homelab focused on observability, log centralization, and security monitoring using Docker containers.

## Current stack
- Grafana
- Loki
- Promtail
- Suricata (in progress)

The objective is to build a lightweight but realistic infrastructure environment similar to what can be found in production systems:
- Centralized logging
- Container observability
- Security event monitoring
- Network telemetry
- Dashboarding and alerting

---

## Current Features

### Grafana
- Log visualization
- Dashboard management
- Loki datasource integration
- Container log exploration

### Loki
- Centralized log storage
- Local filesystem storage backend
- TSDB mode enabled

### Promtail
- Docker log collection
- Label extraction from containers
- Forwarding logs to Loki

### Suricata
- Configuration structure prepared
- Rules directory prepared
- Integration work pending

---

## Architecture

```text
Docker Containers / Host Logs
            |
            v
        Promtail
            |
            v
           Loki
            |
            v
         Grafana
```

---

## Future Additions
- Router/syslog ingestion
- IDS alert visualization
- Metrics stack
- Alertmanager
- Network dashboards
- Threat detection pipelines

---

## Directory Structure

```text
.
├── docker-compose.yml
├── grafana/
│   ├── dashboards/
│   ├── provisioning/
│   └── data/
├── loki/
│   ├── config/
│   └── data/
├── promtail/
│   └── config/
├── suricata/
│   ├── config/
│   └── rules/
├── scripts/
├── docs/
├── samples/
├── secrets/
└── README.md
```

---

## Services

| Service  | Purpose |
|----------|----------|
| Grafana  | Visualization |
| Loki     | Log aggregation |
| Promtail | Log shipping |
| Suricata | IDS / Security monitoring |

---

## Startup

```bash
docker compose up -d
```

Check logs:

```bash
docker logs loki
docker logs grafana
docker logs promtail
```

---

## Access

| Service | URL |
|----------|-----|
| Grafana | http://localhost:3000 |
| Loki API | http://localhost:3100 |

---

## Notes
- Runtime data directories are excluded from Git
- Secrets are not intended to be committed
- Project under active development
