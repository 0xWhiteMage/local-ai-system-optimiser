# Wave: entry 4582 (2026-12-26)

## 4582. when available page cache is about 45 percent of model size loading latency increases 38 percent because eviction of not-yet-consumed pages lands on the critical path — measurement — https://www.usenix.org/system/files/fast26-liu-yubo.pdf

- Grade: A- (peer-reviewed measurement, FAST)
- Bucket: linux-memory. The page-cache sizing exact for model loading: insufficient cache forces eviction-refault loops on the loading path making memory headroom a startup-latency variable — 45 percent cache costs 38 percent. Eviction critical path. Headroom matters.
