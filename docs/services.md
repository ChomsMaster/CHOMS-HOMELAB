# CHOMS Platforms services

This page identifies service roles. The [29 November runtime inventory](inventory/RUNTIME_2026-11-29.md)
records which workloads were Ready in Kubernetes.

| Service | Role | Evidence or guide |
| --- | --- | --- |
| CHOMS Master website | Public business website | [Website](https://chomsmaster.com/) |
| CHOMS Project Manager | Project planning application with separate database workload | [Deployment guide](../stacks/kubernetes/choms-project-manager/README.md) |
| CHOMS Memory | Internal memory and separate MCP integrations for Codex and Hermes | [Runbook](operations/CHOMS_MEMORY.md) |
| Nextcloud | File storage and collaboration | [Runtime inventory](inventory/RUNTIME_2026-11-29.md) |
| Traefik, cert-manager and Authelia | Gateway, certificate management and authentication | [Architecture](architecture.md) |
| Prometheus, Grafana, Alloy, Loki and Uptime Kuma | Metrics, logs and availability monitoring | [Runtime inventory](inventory/RUNTIME_2026-11-29.md#shared-services) |

The [Gateway and certificate snapshot](inventory/RUNTIME_2026-11-29.md#gateway-and-certificates)
records the configured routes, a programmed Traefik Gateway and two Ready
certificates. Route attachment and external client authentication are separate checks.
