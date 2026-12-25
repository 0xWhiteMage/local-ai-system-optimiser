# Wave: entry 1760 (2026-12-25)

## 1760. rtx 5090 35-minute soak: 90 seconds of mystery low utilization at load start while requests stalled — then sustained 100 percent with zero throttling, clocks uncorrelated with temperature — lucas rangel measurement — https://lucas.rangeltech.net/articles/soak-test-rtx-5090/
- Grade: B+ (detailed telemetry measurement)
- Bucket: measurement-methodology. Even well-instrumented runs have unexplained warm-up structure: 90 seconds of 0-29% utilization while the load generator stalled — cause unknown despite full telemetry. Warm-up periods in serving benchmarks are not passive ramp but active system state changes. Soak-test discipline: the card did not throttle, but one machine one time-of-day is correctly labelled as one data point.
