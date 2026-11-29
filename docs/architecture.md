# CHOMS Platforms architecture

CHOMS Platforms runs its application workloads on a three-node K3s cluster.
The 29 November 2026 capture shows one control plane and two additional Ready
nodes. The single control plane is an availability constraint.

| Layer | Role |
| --- | --- |
| Edge | MetalLB and Traefik provide the Kubernetes entry layer. cert-manager manages certificates for configured routes. |
| Identity | Authelia guards selected services. Each application's external access is verified separately. |
| Applications | The CHOMS Master website, Project Manager, CHOMS Memory and Nextcloud run as Kubernetes workloads. |
| Data | PostgreSQL, MariaDB and Redis serve applications. The observed provisioners support local and NFS-backed storage. |
| Operations | Prometheus, Grafana and Alertmanager support monitoring. Alloy and Loki support logging. Uptime Kuma monitors availability. |

See the [dated runtime inventory](inventory/RUNTIME_2026-11-29.md) for readiness
and the [October baseline](inventory/BASELINE_2026-10-23.md) for earlier topology.
The [public scope](operations/PUBLIC_SCOPE.md) defines what this repository
represents. The Docker Compose layout belongs to the earlier homelab phase.
