# Wave: entry 2333 (2026-12-25)

## 2333. swappiness tradeoff validated by kubernetes team: high favors file cache at io cost, low delays but never disables swap — workload-dependent choice — vendor documentation — https://kubernetes.io/blog/2025/08/19/tuning-linux-swap-for-kubernetes-a-deep-dive/
- Grade: A (vendor engineering documentation with measurements)
- Bucket: memory-management. Authoritative confirmation of the swappiness mechanics: zero does not disable swap, high values trade io latency for cache retention. The correct value is workload-dependent — matches the project's read-only advisory posture. Inference's mmap-heavy usage pattern sits in the file-cache-sensitive regime, complicating simple answers.
