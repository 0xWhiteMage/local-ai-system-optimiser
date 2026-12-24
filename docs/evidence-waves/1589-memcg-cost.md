# Wave: entry 1589 (2026-12-24)

## 1589. memcg charging became a network-workload bottleneck: the optimization series cut atomic operations and eliminated false sharing to recover throughput — kernel patch measurement — https://lwn.net/Articles/906073/
- Grade: B+ (kernel-developer measurements)
- Bucket: cgroups. Memory accounting is not free: memcg charge paths became the measured bottleneck for network-heavy workloads until batched charging and cache-line separation fixed it. Containerised inference pays accounting costs proportional to allocation rate — kernel version and cgroup configuration again move the floor beneath the application.
