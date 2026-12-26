# Wave: entry 4698 (2026-12-26)

## 4698. each block device is drained by a single kernel flusher thread and adding drains rather than bandwidth cuts throttle pauses 70 percent max latency 59 percent while raising throughput 23 percent with stalls invisible to iostat — measurement — https://arxiv.org/abs/2609.12597

- Grade: B+ (controlled measurement, eBPF-instrumented)
- Bucket: linux-memory. The writeback serialization: one flusher per device makes buffered io bandwidth-independent of drain capacity making multi-device splitting a stall remedy invisible to standard monitoring — single flusher. invisible stalls. drains not bandwidth.
