# Wave: entry 4916 (2026-12-26)

## 4916. cores in deep sleep states suffer up to 10 times higher wakeup latencies under idle conditions but sleep state setting has no effect on latency or power under continuous load — measurement — https://www.osadl.org/Effect-of-sleep-state-setting-on-latency.qa-farm-c-states-latency-power+M5ffe3db2004.0.html

- Grade: A- (controlled measurement, OSADL real-time test farm)
- Bucket: linux-power. The cstate tradeoff exact: deep idle costs 10x latency only when idle but nothing under load making cstate policy a latency-versus-idle-power exchange — tradeoff measured. load-dependent correct.
