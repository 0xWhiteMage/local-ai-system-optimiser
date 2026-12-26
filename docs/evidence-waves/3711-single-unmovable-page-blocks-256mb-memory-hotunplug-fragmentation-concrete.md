# Wave: entry 3711 (2026-12-26)

## 3711. a single unmovable allocation blocks an entire 256mb memory block from hotunplug: fragmentation is not statistical but concrete with individual pages preventing large-scale memory operations — measurement — https://acm-stag.literatumonline.com/doi/pdf/10.1145/3453933.3454010

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The fragmentation granularity documented concretely: memory operations succeed or fail on single-page placement not average fragmentation — the unmovable minority controls the achievable outcome. virtio-mem granularity exists precisely because dimm-granularity hotplug failed this way. Memory management must track placement not just quantities.
