# CHOMS Platforms case study

## From home server to Kubernetes platform

I started with a home server for a personal automation project. As the number of
services grew, I moved toward a multi-node K3s platform with shared ingress,
authentication, storage, and observability. The platform now hosts my web
projects alongside services I use to operate and monitor them.

## Decisions and trade-offs

| Decision | Why it matters |
| --- | --- |
| Three nodes with one control plane | Workloads can run across nodes. Control-plane resilience remains a separate concern. |
| Shared gateway and authentication | Traefik and Authelia give protected applications a common entry point while the public website remains accessible. |
| Dedicated application and database workloads | CHOMS Project Manager makes the application and database lifecycle explicit. |
| Git-based configuration and validation | Repository checks test the published configuration. Terraform adoption is documented as import-first, with runtime acceptance tracked separately. |
| Public documentation with a defined scope | The public repository explains the architecture and operating decisions. Private extensions are maintained separately. |

## What you can inspect

- [CHOMS Project Manager application](../apps/choms-project-manager/README.md)
  and [deployment notes](../stacks/kubernetes/choms-project-manager/README.md).
- [October architecture and inventory baseline](../docs/inventory/BASELINE_2026-10-23.md)
  and the [November operational snapshot](../README.md#architecture).
- [Local validation evidence](../docs/operations/LOCAL_VALIDATION.md),
  [recovery procedure](../docs/operations/REBUILD_RUNBOOK.md), and
  [roadmap](../ROADMAP.md).
