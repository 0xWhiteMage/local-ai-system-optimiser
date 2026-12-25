# Wave: entry 1837 (2026-12-25)

## 1837. llama.cpp upstream quantifies the hybrid spill: threads landing on e-cores or smt siblings stall fast p-cores at openmp barriers, degrading generation over 50 percent — engine-level p-core affinity — upstream evidence — https://github.com/ggml-org/llama.cpp/pull/32147
- Grade: A- (upstream engineering with measurements)
- Bucket: scheduling. The hybrid-intel harm now quantified inside the engine itself: memory-bandwidth-bound gemv means the slowest thread sets the pace at every barrier, so a single e-core spill costs half of throughput. This is the mechanism behind the project's hybrid advisory — and the fix is engine-owned affinity, not os-level pinning, because the engine knows its barrier structure. Validates read-only advisory posture with engine-side evidence.
