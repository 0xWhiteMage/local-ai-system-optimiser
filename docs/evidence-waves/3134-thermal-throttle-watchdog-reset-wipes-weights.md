# Wave: entry 3134 (2026-12-26)

## 3134. thermal throttling can breach cuda watchdog timeouts forcing driver resets that wipe model weights and kv cache: the throughput cost is catastrophic reloading, not just clock reduction — measurement — https://wangdan.people.ust.hk/Publication/sigenergy-eir-final164.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: thermals. The throttle cascade documented: thermal events escalate beyond frequency loss into full state loss — a throttling episode costs the entire reload path, converting seconds of thermal violation into minutes of recovery. Thermal management is availability management for inference serving. The worst case is not slow inference but no inference during reload.
