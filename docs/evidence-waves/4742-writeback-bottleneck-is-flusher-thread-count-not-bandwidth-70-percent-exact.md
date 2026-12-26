# Wave: entry 4742 (2026-12-26)

## 4742. adding flusher drains rather than bandwidth cuts dirty throttle pauses 70 percent max transaction latency 59 percent and raises throughput 23 percent because each device drains through a single kernel thread — measurement — https://arxiv.org/abs/2609.12597

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The writeback structural bottleneck: single-flusher-per-device serialization not bandwidth creates dirty stalls invisible to iostat making volume splitting the actual fix — thread-limited. invisible stalls. topology fixable.
