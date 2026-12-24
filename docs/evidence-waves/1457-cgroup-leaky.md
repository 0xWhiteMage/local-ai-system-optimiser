# Wave: entry 1457 (2026-12-24)

## 1457. cgroup memory isolation is leaky in production: page cache evictable by anonymous memory, stealable across cgroups, and swappable arbitrarily — linkedin production study — https://doi.org/10.1109/iccnc.2017.7876184
- Grade: A- (production investigation at scale)
- Bucket: containers. LinkedIn's production cgroup memory pitfalls: memory is not truly reserved; anonymous memory can evict a cgroup's page cache; the OS can steal page cache from any cgroup and swap any cgroup — memory isolation is advisory not hard. Container memory limits shape pressure but don't guarantee residency: another reason the cgroup-limit protection approach fails inference workloads.
