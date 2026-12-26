# Wave: entry 3612 (2026-12-26)

## 3612. balance dirty pages is a global throttle so one cgroup dirtying faster than storage can drain causes every writer on the host to park including cgroups that dirtied nothing: multi-second stalls in production — kernel rfc — https://lists.openwall.net/linux-kernel/2026/05/01/1136

- Grade: B+ (upstream kernel rfc with production evidence)
- Bucket: linux-memory. The dirty-throttle scope blindness documented: writeback control operates host-wide while accountability is per-cgroup — a noisy neighbor throttles innocent tenants. The mismatch between accounting granularity and actuation granularity is the mechanism. Inference hosts sharing with write-heavy work inherit stalls they did not cause.
