# CHOMS Platforms

[![Repository Check](https://github.com/ChomsMaster/CHOMS-HOMELAB/actions/workflows/repository-check.yml/badge.svg)](https://github.com/ChomsMaster/CHOMS-HOMELAB/actions/workflows/repository-check.yml)

A self-hosted platform engineering portfolio by Oscar Salcedo. CHOMS Platforms
grew from a homelab built to host an automation project into a Kubernetes
platform for operating my own applications and shared services.

- **CHOMS Project Manager** runs in a dedicated namespace with a separate
  database workload.
- **CHOMS Master website** runs with two ready replicas.
- **CHOMS Memory** runs with Cognee, PostgreSQL, and separate MCP deployments
  for Codex and Hermes.

```mermaid
flowchart TD
  WebClients[Web clients] --> Gateway[MetalLB and Traefik Gateway]
  Gateway --> Site[CHOMS Master website]
  Gateway --> Auth[Authelia]
  Auth --> Manager[CHOMS Project Manager]
  Manager --> Database[Project database]
  Agents[Codex and Hermes] --> MCP[Separate MCP deployments]
  MCP --> Memory[CHOMS Memory]
  Memory --> Backend[Cognee and PostgreSQL]
```

**Operational snapshot (29 November 2026).** Three Ready nodes running K3s
`v1.36.2+k3s1`, one control-plane node, 22 active namespaces and two CronJobs.
These figures describe the observed cluster. The
[public scope](docs/operations/PUBLIC_SCOPE.md) covers a subset of its configuration.
See the [October baseline](docs/inventory/BASELINE_2026-10-23.md) for historical context.

**Skills demonstrated:** Linux/Kubernetes operations, Gateway API/TLS/identity,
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

**Runtime update — 25 October 2026:** OmniRoute dashboard behind Authelia;
API available only through a private ClusterIP and a loopback SSH tunnel.
Independent backup and restore verification remain pending.
Cognee public-corpus retrieval and restart persistence are verified;
CHOMS Memory now provides eight authenticated internal MCP tools to Codex/Hermes;
synthetic E2E and purge are verified. Real memories remain backup-policy gated.
See the [memory runbook](docs/operations/CHOMS_MEMORY.md).

**Start here:** [architecture and inventory](docs/inventory/BASELINE_2026-10-23.md) ·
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
