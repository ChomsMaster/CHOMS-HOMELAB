# Storage inventory

The [29 November 2026 runtime inventory](RUNTIME_2026-11-29.md#persistent-storage)
records 25 Bound claims and four storage classes.

| Storage class role | Reclaim policy | Binding | Expansion |
| --- | --- | --- | --- |
| Default K3s local storage | Delete | WaitForFirstConsumer | Disabled |
| Two dedicated local storage classes | Retain | WaitForFirstConsumer | Disabled |
| Shared NFS storage | Retain | Immediate | Enabled |

Project Manager's database claim uses the default local class, so deleting the
claim can trigger backing-volume deletion. Nextcloud uses shared NFS. CHOMS
Memory uses a combination of dedicated local storage and shared NFS.
A Bound claim establishes allocation. Recovery evidence is tracked separately in
the [rebuild procedure](../operations/REBUILD_RUNBOOK.md).
