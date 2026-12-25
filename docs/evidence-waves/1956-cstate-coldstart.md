# Wave: entry 1956 (2026-12-25)

## 1956. deep idle costs include microarchitectural cold-start not just transition latency: cache and branch predictor state flushed in deep c-states — c6awarm saves 70 percent energy at 2 percent performance cost by preserving state — architecture analysis — https://dl.acm.org/doi/10.1145/3674734
- Grade: A- (systematic architecture measurement)
- Bucket: cpu-frequency. The hidden cost of deep idle quantified: wake latency is only half the story — the first work after wake runs on a cold microarchitecture (flushed caches, cold predictors), so the performance cost extends well past the wake itself. For inference serving with irregular arrivals, every request can pay cold-start on top of wake. Explains why the damage of c-states exceeds what acpi latency tables predict — validating the project's documented note that real idle costs exceed table values.
