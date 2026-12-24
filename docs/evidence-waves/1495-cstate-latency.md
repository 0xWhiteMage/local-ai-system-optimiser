# Wave: entry 1495 (2026-12-24)

## 1495. c-states multiply network latency 6x on idle systems: 1.2ms ping drops to 200us with deep sleep disabled — measured case study — https://slava.cc/2020/c-states-and-network-latency/
- Grade: B (documented single-system measurement, mechanism consistent with vendor docs)
- Bucket: power-management. C-state latency is user-visible at network scale: an idle Intel box answered ping in 1.2ms versus 200us with C-states disabled — 6x — because wake-from-deep-sleep latency dominates packet response when the system idles between packets. Red Hat documents the mechanism officially: simultaneous multi-core wake storms generate IPI floods that stall the system further. Idle-latency pathology is worst exactly when load is lowest — interactive inference at rest pays it.
