# Wave: entry 5746 (2026-12-26)

## 5746. gb10 cuda allocations bypass cgroup accounting — a 10.7 gb gpu allocation raises memory.current only 377 mb and neither systemd memorymax nor docker memory caps driver allocations making standard container memory containment useless for gpu workloads — reproducible measurement — https://conatus.jahn.ai/ai-engineering/gb10-memory-sizing/

- Grade: B+ (controlled measurement)
- Bucket: gb10-evidence. The containment hole exact: memory limits cannot contain gpu allocations on unified memory making overcommit freeze protection impossible through cgroups — directly validating memory headroom as the only real protection.
