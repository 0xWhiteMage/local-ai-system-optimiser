# Wave: entry 3302 (2026-12-26)

## 3302. a ten-minute surge leaves serving persistently degraded after load returns to normal: median ttft 60s hit rate collapse 0.95 to 0.27 goodput down 3x for an hour — measurement — https://arxiv.org/abs/2612.38927

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The kv metastability trap documented: cache pressure creates self-sustaining failure — queued prefill holds decode memory hostage so the system cannot drain its own queue. The same arrival rate is healthy or degraded depending only on history. Capacity planning must account for hysteresis: recovery requires terminating sessions, not waiting. Serving overload is a trap state not a gradual degradation.
