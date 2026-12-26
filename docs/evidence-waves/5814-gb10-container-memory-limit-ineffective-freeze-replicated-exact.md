# Wave: entry 5814 (2026-12-26)

## 5814. gb10 container memory limits prove ineffective against unified memory exhaustion with a training run freezing the entire machine overnight requiring physical power cycle and 15 hours recovery independent replication of the overcommit freeze with prometheus telemetry — reproducible production incident — https://blog.juniverse.app/en/blog/ep07-unified-memory-oom/

- Grade: B (reproducible production incident)
- Bucket: gb10-evidence. Freeze replication three: container memory limits structurally cannot contain unified memory allocations making cgroup containment unfixable from userspace — detection and headroom the only defenses.
