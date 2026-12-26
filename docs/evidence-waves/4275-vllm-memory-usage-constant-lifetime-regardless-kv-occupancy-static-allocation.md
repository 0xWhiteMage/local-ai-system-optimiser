# Wave: entry 4275 (2026-12-26)

## 4275. vllm memory usage is constant for the life of the process regardless of kv cache occupancy: memory is pre-allocated statically making memory utilization meaningless as a capacity signal — measurement — https://doi.org/10.60087/jaigs.v10i01.514

- Grade: B+ (technical analysis)
- Bucket: serving. The static allocation documented: vllm memory usage is fixed at startup making memory metrics useless for capacity management — memory is pre-allocated. Utilization is constant. Dynamic signals needed.
