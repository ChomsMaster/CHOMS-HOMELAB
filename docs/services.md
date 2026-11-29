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

Kubernetes readiness and external access are separate checks. Route attachments,
TLS and client authentication need separate evidence for each endpoint.
