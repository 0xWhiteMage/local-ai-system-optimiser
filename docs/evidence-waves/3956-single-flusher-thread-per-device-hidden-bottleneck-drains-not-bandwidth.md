# Wave: entry 3956 (2026-12-26)

## 3956. kernel io stalls are invisible to standard counters: each device drains through a single flusher thread and adding drains not bandwidth cuts throttle pauses 70 percent and max latency 59 percent — measurement — https://arxiv.org/abs/2609.12597

- Grade: A- (controlled measurement)
- Bucket: linux-io. The writeback drain bottleneck documented: dirty page writeback is serialized per-device making io parallelism a device-count property not a bandwidth property — stalls invisible to iostat. Buffered io scalability is drain-count-limited. Write heavy workloads hit hidden kernel serialization.
