# Wave: entry 3765 (2026-12-26)

## 3765. redis official vendor documentation requires transparent hugepages disabled with never because thp induces latency: major vendor-grade evidence against unconditional thp — measurement — https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/

- Grade: A (vendor documentation)
- Bucket: thp. Vendor-grade evidence bearing on the experimental thp tier: redis joins oracle mongodb and sap in mandating thp-off for their workloads while other vendors recommend it for theirs — the vendor consensus is genuinely per-application confirming no universal system-level default exists. Inference workloads share redis-like random-access patterns in kv cache. Experimental placement confirmed correct.
