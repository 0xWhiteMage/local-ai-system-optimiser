# Wave: entry 2099 (2026-12-25)

## 2099. memory.high direct-reclaim stalls broke production slas: facebook kernel patch adds asynchronous reclaim eliminating all direct reclaim from affected workloads — kernel patch evidence — https://lkml.iu.edu/hypermail/linux/kernel/2002.2/03982.html
- Grade: A (kernel patch, production-motivated)
- Bucket: containers. The memory.high mechanism evidence from the kernel side: container migration injected direct-reclaim stalls where kswapd used to absorb them — sla-breaking latencies. Facebook's fix (async high reclaim) is in modern kernels but the grace-buffer fallback remains: exceeding the buffer still throttles. Explains which kernel versions suffer the quadratic throttle behavior — the failure mode is version-dependent.
