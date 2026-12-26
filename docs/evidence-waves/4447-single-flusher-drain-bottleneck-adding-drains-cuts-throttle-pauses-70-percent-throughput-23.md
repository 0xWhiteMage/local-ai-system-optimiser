# Wave: entry 4447 (2026-12-26)

## 4447. adding kernel flusher drains not bandwidth cuts throttle pauses by 70 percent reduces maximum transaction latency by 59 percent and raises throughput by 23 percent — measurement — https://arxiv.org/abs/2609.12597

- Grade: A- (controlled measurement, ebpf)
- Bucket: linux-memory. The flusher parallelism win documented: io drain parallelism not bandwidth is the bottleneck making single-device writeback a hidden serialization point — drains not bandwidth. Parallelism wins. Serialization hidden.
