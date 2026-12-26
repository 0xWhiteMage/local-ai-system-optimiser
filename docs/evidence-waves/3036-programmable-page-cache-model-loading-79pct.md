# Wave: entry 3036 (2026-12-26)

## 3036. programmable kernel page-cache policy reduces model loading latency up to 79 percent and improves inference throughput 36 percent in elastic deployment: cache policy is the loading-performance lever — fast measurement — https://www.usenix.org/system/files/fast26-liu-yubo.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The loading-bottleneck intervention measured at kernel level: default cache policy knows nothing about model-weight access patterns, and io-template-informed prefetch plus eviction beats both eager loading and full caching. Validates the loading-path evidence base: model loading is os-mediated, and the os layer is where the gains are. Kernel cache policy is tunable infrastructure, not fixed cost.
