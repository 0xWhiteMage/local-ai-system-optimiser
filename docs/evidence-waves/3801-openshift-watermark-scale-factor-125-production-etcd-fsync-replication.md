# Wave: entry 3801 (2026-12-26)

## 3801. openshift production incidents root-caused to default watermarks forcing direct reclaim: etcd fsync p99 degraded 140ms versus 6ms healthy with watermark scale factor 125 the remediation — measurement — https://github.com/openshift/release/pull/90669

- Grade: A (production incident remediation)
- Bucket: linux-memory. Second independent production validation of the watermark tuning target: transient multi-gb anonymous growth drops nodes through the default 27mb reclaim band into direct reclaim stalling latency-critical io — the remediation matches the project target exactly. Watermark headroom is production-validated across two independent organizations. Strongest candidate evidence for a read-only-adjacent tuning target.
