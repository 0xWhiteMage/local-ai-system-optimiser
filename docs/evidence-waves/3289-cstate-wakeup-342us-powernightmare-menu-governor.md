# Wave: entry 3289 (2026-12-26)

## 3289. idle state wakeup latencies reach 342 microseconds on skylake-class processors and the menu governor systematically mispredicts idle duration: bursts of short sleeps cause long shallow-sleep waste — measurement — https://doi.org/10.1145/3632366.3632385

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-power. The idle-state latency tax quantified: deep sleep saves power but the wakeup cost lands in the critical path of the next request — bursty inference workloads pay worst-case transitions repeatedly. The governor misprediction is structural: history-based prediction cannot anticipate request arrivals. Explains latency jitter on idle-heavy serving hosts.
