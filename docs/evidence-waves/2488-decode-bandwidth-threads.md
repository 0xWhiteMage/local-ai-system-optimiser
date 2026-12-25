# Wave: entry 2488 (2026-12-25)

## 2488. decode thread scalability follows memory bandwidth not core count: m4 scales to physical cores, intel saturates at few threads — prefill scales to all hardware threads — controlled measurement — https://postprint.net/sources/01a2a836-fd44-7072-a4f1-1ca78188e478
- Grade: B+ (controlled measurement)
- Bucket: cpu-scheduler. The thread-count optimum decomposed by phase and hardware: decode saturates with memory bandwidth — different per system — while prefill keeps scaling with compute. No single thread count serves both phases; the optimum is hardware-and-phase dependent. Replication of the phase-dependent-scaling evidence with cross-architecture measurement.
