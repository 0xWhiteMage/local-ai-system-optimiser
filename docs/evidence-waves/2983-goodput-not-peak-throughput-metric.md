# Wave: entry 2983 (2026-12-26)

## 2983. peak throughput is measured offline at saturation with unbounded queues while production is online tail-latency under bursty load: goodput within slo is the correct comparison metric — benchmark framework documentation — https://www.ijisae.org/index.php/IJISAE/article/view/8406

- Grade: B+ (benchmark methodology)
- Bucket: measurement-methodology. The metric-level mismatch documented: published throughput comparisons measure a quantity production never experiences — saturation with infinite patience. Engine comparisons must use slo-bounded goodput to transfer to production, which is why benchmark rankings and operational experience diverge. Measurement frame determines conclusions before any tuning happens.
