# Wave: entry 3869 (2026-12-26)

## 3869. cgroups provide no memory reservation: the os can steal page cache from any cgroup and swap any cgroup making memory isolation weaker than assumed — measurement — https://doi.org/10.1109/iccnc.2017.7876184

- Grade: B+ (production measurement)
- Bucket: linux-memory. The cgroup memory isolation limits documented at linkedin: memory limits are ceilings not reservations so the kernel reclaims from any cgroup regardless of its limit — anonymous memory can evict page cache within the same cgroup breaking application expectations. Container memory isolation is partial. Memory protection is not memory reservation.
