# Wave: entry 4901 (2026-12-26)

## 4901. contention-aware three-way cpu gpu search reaches 1.61-1.79x prefill speedup on unified memory but decode gains nothing making co-execution phase-selective — measurement — https://arxiv.org/abs/2607.22785

- Grade: B+ (measurement)
- Bucket: apple-silicon. The phase-selective co-execution: prefill compute-bound benefits from cpu gpu splitting while memory-bound decode cannot making unified-memory parallelism prefill-only — phase-shaped. validated.
