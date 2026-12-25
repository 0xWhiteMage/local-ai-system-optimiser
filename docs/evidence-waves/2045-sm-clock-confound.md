# Wave: entry 2045 (2026-12-25)

## 2045. sm utilization can exceed gpu utilization because the metrics have different clock bases: utilization metrics are clock-frequency-confounded — cluster telemetry analysis — https://dl.acm.org/doi/10.1145/3784828.3785156
- Grade: A- (production cluster telemetry analysis)
- Bucket: measurement. A new measurement confound documented: sm utilization is measured in cycles, gpu utilization in time — so dvfs clock changes during measurement make the two incomparable, and neither means what operators assume. High gpu utilization with low sm utilization identifies launch-bound applications. Utilization monitoring for inference needs clock-aware interpretation — a number without its clock base is not a number.
