# Wave: entry 2749 (2026-12-26)

## 2749. openshift production root-causes etcd fsync latency regression to direct reclaim: transient multi-gb growth drops nodes through the 27mb default watermark band — watermark_scale_factor 125 is rhel documented recommendation for latency-sensitive hosts — production incident analysis — https://github.com/openshift/release/pull/90669

- Grade: A- (production incident analysis with vendor-documented remediation)
- Bucket: linux-memory. The watermark mechanism validated end-to-end in production: a 27mb-wide background reclaim band on 16gb nodes means direct reclaim is the default response to any multi-gb transient — p99 fsync 140ms versus 6ms healthy, liveness probes failing, mmap pages evicted at 99 major faults per second. Raising watermarks converts the direct-reclaim cliff into gradual background reclaim. Red hat's documented 125 recommendation for latency-sensitive hosts is exactly what the project's watermark target implements — vendor-documented production validation.
