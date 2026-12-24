# Wave: entry 1744 (2026-12-24)

## 1744. memory bandwidth saturation point differs by machine: one ryzen core nearly saturates, vm i7 needs two threads, i5 keeps gaining to four — and compute-bound versus memory-bound diagnosis requires a thread sweep — three-cpu measurement — https://www.bigiron.cc/guides/predicting-local-llm-speed-from-memory-bandwidth-tested-on-three-cpus
- Grade: B+ (controlled cross-machine measurement)
- Bucket: measurement-methodology. The optimal thread count is machine-specific because bandwidth saturation points differ 4x across cpus — there is no universal core-count advice even within cpu-only inference. And the diagnostic is runnable: if generation flattens while cores remain, memory-bound; if still climbing, compute-bound. Thread sweeps are the correct first measurement, before any tuning.
