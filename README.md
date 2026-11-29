<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/choms-master-white.svg">
    <img src="assets/branding/choms-master-black.svg" width="330" alt="CHOMS Master">
  </picture>
</div>

# CHOMS Platforms

**Self-hosted Kubernetes platform and DevOps portfolio by Oscar Salcedo.**

I built the first homelab to host a personal automation project. It grew into a
platform where I deploy my own applications and operate the infrastructure they
share: ingress, identity, storage, metrics, logging, and recovery.

[![Architecture](assets/branding/architecture.svg)](#architecture)
[![Case study](assets/branding/case-study.svg)](portfolio/case-study.md)
[![Operations](assets/branding/operations.svg)](#engineering-and-operational-evidence)
[![Roadmap](assets/branding/roadmap.svg)](ROADMAP.md)

[![Repository Check](https://github.com/ChomsMaster/CHOMS-HOMELAB/actions/workflows/repository-check.yml/badge.svg)](https://github.com/ChomsMaster/CHOMS-HOMELAB/actions/workflows/repository-check.yml)

## Projects on the platform

| Project | What it demonstrates | Explore |
| --- | --- | --- |
| **CHOMS Project Manager** | Deploying a multi-project application with REST and MCP interfaces, a dedicated namespace, and a separate PostgreSQL workload | [Application](apps/choms-project-manager/README.md) · [Deployment](stacks/kubernetes/choms-project-manager/README.md) |
| **CHOMS Master website** | Running the business website on Kubernetes with two ready replicas in the November snapshot | [Visit the website](https://chomsmaster.com/) |
| **CHOMS Memory** | Operating a private memory service with Cognee, PostgreSQL, and dedicated MCP deployments for Codex and Hermes | [Operational runbook](docs/operations/CHOMS_MEMORY.md) |

## Architecture

```mermaid
flowchart TD
  Clients[Web clients] --> Gateway[MetalLB and Traefik Gateway]
  Gateway --> Web[Public website]
  Gateway --> Protected[Protected applications]
  Authelia[Authelia] -. authentication .-> Protected
  Protected --> Data[Database workloads]
  Data --> Storage[Persistent storage]
```

| Layer | Components and role |
| --- | --- |
| Compute | K3s on three Debian nodes with a single control plane |
| Edge and access | MetalLB and Traefik for ingress, cert-manager for certificates, Authelia for protected applications |
| Data | PostgreSQL, MariaDB and Redis serve application workloads. Storage options include NFS and local provisioning. |
| Observability | Prometheus and Grafana for metrics, Alloy and Loki for logs |
| Recovery | Versioned recovery procedures and an encrypted private recovery kit design |

**[Operational snapshot (29 November 2026)](docs/inventory/RUNTIME_2026-11-29.md).** Three Ready nodes running K3s
`v1.36.2+k3s1`, one control-plane node, 22 active namespaces, and two CronJobs.
Project Manager and its database each showed one ready replica. The website
showed two. The [October baseline](docs/inventory/BASELINE_2026-10-23.md) is
retained for historical comparison. The [public checkout](docs/operations/PUBLIC_SCOPE.md)
covers a subset of the platform.

## Engineering and operational evidence

Linux/Kubernetes operations, Gateway API/TLS/identity,
metrics and logs, NFS persistence, reproducible Helm configuration, local CI
validation, staged network isolation and recovery-focused infrastructure code.
Terraform Kubernetes/Helm adoption and an encrypted private recovery kit extend the platform;
Ansible currently covers a node baseline, not complete provisioning.

| Delivery phase | Code/documentation | Operational acceptance |
|---|---|---|
| 1. Shared validation + CI | Implemented | See [validation evidence](docs/operations/LOCAL_VALIDATION.md) |
| 2. NetworkPolicies | Drafted for 13 public namespaces | Not applied; CNI/flows need testing |
| 3. Terraform + recovery kit | Implemented, import-first | Not imported/exported; rebuild drill pending |
| 4. Job retention + cleanup | Implemented/runbook | Not deployed; nothing deleted |
| 5. Documentation + public review | Root notes archived; roadmap reconciled | Owner review pending |

**Historical runtime evidence (25 October 2026).** OmniRoute dashboard behind Authelia;
API available only through a private ClusterIP and a loopback SSH tunnel.
Independent backup and restore verification remain pending.
Cognee public-corpus retrieval and restart persistence are verified;
CHOMS Memory now provides eight authenticated internal MCP tools to Codex/Hermes;
synthetic E2E and purge are verified. Real memories remain backup-policy gated.
See the [memory runbook](docs/operations/CHOMS_MEMORY.md).

**Start here** · [platform architecture](docs/architecture.md) · [service catalog](docs/services.md) · [October baseline](docs/inventory/BASELINE_2026-10-23.md) ·
[network rollout](docs/operations/NETWORK_POLICIES.md) ·
[Terraform adoption](terraform/environments/homelab/IMPORT.md) ·
[recovery kit](docs/operations/RECOVERY_KIT.md) ·
[private API gateway](docs/operations/OMNIROUTE.md) ·
[private Cognee API and local code memory](docs/operations/MEMORY_PLATFORM.md) ·
[rebuild procedure](docs/operations/REBUILD_RUNBOOK.md) ·
[cleanup](docs/operations/CLEANUP_RUNBOOK.md) · [public scope](docs/operations/PUBLIC_SCOPE.md) ·
[current roadmap](ROADMAP.md).

Local check: `./scripts/validate.sh`. No cluster or cloud access is needed;
missing tools are reported; security findings remain visible as advisory backlog. Deployment,
imports and recovery drills are separate operator decisions. Author: Oscar Salcedo.
