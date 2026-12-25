# Wave: entry 1801 (2026-12-25)

## 1801. default reclaim watermarks insufficient for burst allocation: transient multi-gb anonymous growth dropped nodes into direct reclaim, stalling etcd wal fsync to p99 140ms versus 6ms healthy — openshift production root-cause — https://github.com/openshift/release/pull/90669
- Grade: A (production incident root-cause with fix in test)
- Bucket: memory-management. The default watermark_scale_factor 10 leaves only a ~27MB reclaim band on 16GB nodes — multi-GB allocation bursts pass straight through it into direct reclaim, and everything allocating stalls synchronously. Production evidence for burst-dependent watermark sizing: inference model loads are exactly multi-GB bursts. The tuning exists because the default is calibrated for gradual pressure, not allocation spikes.
