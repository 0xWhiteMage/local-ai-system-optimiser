# Wave: entry 3382 (2026-12-26)

## 3382. kv pool saturation produces a discontinuous latency wall: running count drops to zero instantly and never recovers because open-loop arrivals keep coming — 90 second tests cannot see it — measurement — https://arxiv.org/html/2607.02640

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The memory-cliff mechanism captured live: latency flat at milliseconds then jumps to seconds in one step — the trigger is pool exhaustion not compute. Duration not concurrency exposes it: short benchmarks certify systems that fail in production. Benchmark length is itself a validity variable for memory-bound serving.
