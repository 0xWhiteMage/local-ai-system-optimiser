# Wave: entry 2464 (2026-12-25)

## 2464. multi tenant co location inflates memcached tail latency 22x: 383 to 8479 microseconds at fixed throughput — batch jobs take 3-5x longer — measurement — https://doi.org/10.1145/3472883.3486997
- Grade: A- (peer-reviewed measurement)
- Bucket: serving-config. The co-location interference magnitude quantified: neighbors cost orders of magnitude at the tail, not percent. Multi-tenant inference serving inherits this — the noisy-neighbor problem is a first-order capacity factor. Capacity measurements in isolation don't transfer to shared environments; replication of the measurement-context evidence with production-relevant magnitude.
