# Wave: entry 2607 (2026-12-25)

## 2607. cgroup memory limits count page cache: a service reading large files can reach its limit with cache alone and spend time reclaiming its own cache — operational analysis — https://hftlie.com/ch13/
- Grade: B+ (operational analysis)
- Bucket: containers. Critical deployment interaction for inference: model file reads count against cgroup memory limits — an inference server with a tight memorymax can throttle itself merely by loading models through the page cache. Memory limits for inference services must account for cache or use direct io. Explains otherwise mysterious container throttling during model loads — validates the cgroup detection evidence with the mechanism.
