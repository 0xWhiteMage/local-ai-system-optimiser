# Wave: entry 5114 (2026-12-26)

## 5114. compact stall counts events not milliseconds and successful compaction may still have been expensive making the counter insufficient for latency diagnosis — kernel documentation — https://oneuptime.com/blog/post/2026-11-20-thp-allocation-stalls-compaction-defrag-policy/view

- Grade: A- (kernel source analysis)
- Bucket: linux-memory. The compaction measurement warning: stall counters do not measure time making compaction cost invisible in standard metrics — diagnostic gap documented.
