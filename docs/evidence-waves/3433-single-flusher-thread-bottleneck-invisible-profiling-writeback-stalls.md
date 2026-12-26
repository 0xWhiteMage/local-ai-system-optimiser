# Wave: entry 3433 (2026-12-26)

## 3433. each block device is drained by a single kernel flusher thread over a high-latency shallow-queue path: dirty throttling pauses writes and even reads that must evict dirty pages — measurement — https://arxiv.org/abs/2609.12597

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The writeback serialization bottleneck documented: kernel-internal stalls invisible to standard profiling cost substantial provisioned io capacity in cloud oltp. Reads stall on write backlog — the writeback path contaminates the read path. Kernel structural limitation no sysctl exposes.
