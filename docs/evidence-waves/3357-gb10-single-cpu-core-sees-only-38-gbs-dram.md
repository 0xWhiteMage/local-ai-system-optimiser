# Wave: entry 3357 (2026-12-26)

## 3357. one cpu core on the gb10 sees only 38 gb/s from dram — 14 percent of the gpu peak: cpu memory parallelism is the constraint — measurement — https://gpuwerk.com/dgx-spark/guides/dgx-spark-memory-bandwidth-measured/

- Grade: B+ (controlled measurement)
- Bucket: gb10-hardware. The per-core bandwidth ceiling quantified on target hardware: a single core cannot use more than a fraction of memory bandwidth because outstanding-miss parallelism is architecturally limited. Explains why cpu-side inference or data loading needs many threads: bandwidth per core is fixed by hardware. Matches the per-core memory-parallelism evidence measured elsewhere.
