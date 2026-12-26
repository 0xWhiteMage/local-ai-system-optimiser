# Wave: entry 3052 (2026-12-26)

## 3052. perf sampling overhead scales with frequency: 2.5 percent at the default 4khz rising to 9.8 percent at 12khz — observability costs the performance it measures — measurement — https://hdl.handle.net/10012/10184

- Grade: B+ (controlled measurement)
- Bucket: measurement-methodology. The observer-cost quantified for the standard profiler: sampling-based profiling is itself a performance variable, and high-resolution measurement meaningfully perturbs short-burst workloads like decode steps. Counting mode is nearly free; sampling mode is not. Measurement methodology must budget its own overhead, especially at the millisecond timescales inference operates at.
