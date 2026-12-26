# Wave: entry 3318 (2026-12-26)

## 3318. cpu frequency transition latency changes with time since last switch: 38us immediately after versus 69-272us in a 200us periodic pattern after 2ms idle — measurement — https://research.spec.org/icpe_proceedings/2024/proceedings/p95.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-frequency. The dvfs history-dependence documented: the hardware votes on frequency at fixed periodic boundaries — the cost of a transition depends on where in the voting cycle you ask. Explains irreproducible frequency-related latency measurements: dvfs behavior is a hidden state variable. Bursty inference workloads pay different ramp costs depending on their own recent timing.
