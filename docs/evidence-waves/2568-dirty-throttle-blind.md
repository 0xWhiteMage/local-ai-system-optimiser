# Wave: entry 2568 (2026-12-25)

## 2568. dirty ratio throttling forces blind sleep on write threads: long standing kernel code performs unnecessary aging and locking during buffered io — kernel patch measurement — iccd — https://doi.org/10.1109/iccd58817.2023.00078
- Grade: A- (peer-reviewed kernel measurement)
- Bucket: storage-io. The dirty page throttle mechanism examined and found crude: write threads sleep blindly to maintain predetermined ratios — the throttle is workload insensitive. Kernel improvements removing unnecessary aging and locks improve tail latency and write throughput. Validates the dirty-tuning skepticism: the mechanism itself is acknowledged suboptimal in the peer reviewed kernel literature.
