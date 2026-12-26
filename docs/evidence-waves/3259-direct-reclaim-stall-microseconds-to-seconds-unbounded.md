# Wave: entry 3259 (2026-12-26)

## 3259. direct reclaim stalls range from microseconds to seconds depending on writeback and scan requirements: the allocating thread does the kernel's work with unbounded duration — kernel documentation — https://hftlie.com/ch11/

- Grade: B+ (kernel-mechanism documentation)
- Bucket: linux-memory. The direct-reclaim tail documented: the stall duration is workload-state-determined and unbounded — allocation latency is not a system property but a victim-of-circumstance. Any allocating thread can inherit seconds of reclaim work. Watermark headroom converts this russian-roulette into background work, which is the entire justification for the watermark target design.
