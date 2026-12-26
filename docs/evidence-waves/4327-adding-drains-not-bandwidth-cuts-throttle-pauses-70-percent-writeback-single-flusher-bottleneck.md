# Wave: entry 4327 (2026-12-26)

## 4327. dirty throttling stalls are invisible to iostat and standard counters and adding drains not bandwidth cuts throttle pauses 70 percent and max transaction latency 59 percent: writeback is flusher-concurrency-limited — measurement — https://arxiv.org/abs/2609.12597

- Grade: A- (controlled measurement, ebpf kernel tracing)
- Bucket: linux-memory. The writeback bottleneck documented: single kernel flusher threads bottleneck dirty page draining making writeback concurrency-limited not bandwidth-limited — drains matter not bandwidth. Stalls invisible. Standard monitoring blind.
