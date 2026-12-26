# Wave: entry 2902 (2026-12-26)

## 2902. oracle compaction internals part 2: proc vmstat tallies scanner work isolation yield and outcomes of direct and background passes — first place to look for compaction involvement in performance issues — vendor documentation — https://blogs.oracle.com/linux/linux-memory-compaction-part-2

- Grade: A- (vendor documentation)
- Bucket: linux-memory. The observability path documented by the vendor: vmstat compaction counters are the first diagnostic exactly as the doctor's compaction-stall detection implements — scanner work, isolation, and outcome counts separate compaction activity from compaction effectiveness. Vendor validation of the shipped detection design: the counters the doctor reads are the counters oracle says to read first.
