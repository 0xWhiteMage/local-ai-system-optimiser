# Wave: entry 1591 (2026-12-24)

## 1591. chunked prefill removes the throughput-latency tradeoff: stall-free scheduling yields 2.6-3.7x serving capacity under tail latency constraints — sarathi measurement — https://www.usenix.org/system/files/osdi24-agrawal.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: serving-scheduling. Prefill-decode interleaving is the scheduling problem: long prefills stall ongoing decodes, so batching gains cost latency. Chunked-prefill eliminates the stall — capacity rises 2.6-3.7x under identical tail-latency constraints. Scheduler generation determines what the hardware can deliver: identical GPUs serve multiples apart depending on engine scheduling policy.
