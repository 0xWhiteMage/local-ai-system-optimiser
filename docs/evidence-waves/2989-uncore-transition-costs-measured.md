# Wave: entry 2989 (2026-12-26)

## 2989. uncore frequency transitions have measurable delay, unavailability gaps, and control-loop latency: memory-system frequency is itself a managed dvfs domain with switching costs — methodology measurement — https://tu-dresden.de/zih/forschung/ressourcen/dateien/projekte/energyefficiency/Energy-Efficiency-Features-of-the-Intel-Skylake-SP-Processor-and-Their-Impact-on-Performance.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-inference. The uncore dvfs machinery characterized: memory-subsystem frequency ramps have the same transition latencies as core dvfs — bursty memory-bound workloads suffer ramp-up stalls invisible in average measurements. Decode bursts on idle systems hit memory at minimum uncore frequency. Another mechanism for the cold-start latency penalty documented in serving.
