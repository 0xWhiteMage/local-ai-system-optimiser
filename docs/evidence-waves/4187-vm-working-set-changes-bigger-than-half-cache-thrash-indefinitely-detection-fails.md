# Wave: entry 4187 (2026-12-26)

## 4187. working set changes bigger than half of cache memory go undetected and thrash indefinitely because the vm active-inactive list ratio prevents recognition: linux cache management has a structural detection blind spot — measurement — https://lwn.net/Articles/580144/

- Grade: A (kernel practitioner analysis)
- Bucket: linux-memory. The cache detection blind spot documented: the vm cannot recognize working set changes larger than half memory making cache management structurally unable to adapt to large workload transitions — cache detection has a capacity limit. Big changes are invisible. Thrashing is permanent.
