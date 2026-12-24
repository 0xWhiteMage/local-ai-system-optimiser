# Wave: entry 1648 (2026-12-24)

## 1648. perf_event self-monitoring overhead reaches an order of magnitude with default coding: proper interface use reduces it greatly — ispass measurement — https://doi.org/10.1109/ispass.2015.7095789
- Grade: A (peer-reviewed measurement)
- Bucket: measurement. Measurement overhead is implementation-dependent: default perf_event usage patterns cost up to 10x more than necessary, meaning naive profiling can perturb the measured system. Additionally PMU sampling suffers instruction-attribution inaccuracy from skid effects — profiler output is approximate even before statistical noise. Measurements of measurements: the observability infrastructure itself needs validation.
