# Wave: entry 3620 (2026-12-26)

## 3620. hugepage page fault latency reaches 378 microseconds versus 3.6 for base pages because zeroing 512x more memory dominates: clearing consumes 97 percent of hugepage fault time — measurement — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf

- Grade: A+ (peer-reviewed measurement)
- Bucket: linux-memory. The thp allocation-cost mechanism quantified exactly: page zeroing is the dominant cost not compaction — hugepages trade rare expensive faults for many cheap ones. The frequency-times-cost product determines net benefit. Interactive workloads pay the tail for batch throughput benefits. The tradeoff shape is zeroing-driven.
