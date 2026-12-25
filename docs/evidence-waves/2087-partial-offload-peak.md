# Wave: entry 2087 (2026-12-25)

## 2087. partial gpu offload beats full offload near the vram edge: peak throughput at 24 of 32 layers on an oversized model — pcie migration caps at 15 gb/s making uvm worse than explicit split — floor-ceiling measurement — https://doi.org/10.5281/zenodo.22181840
- Grade: A- (controlled cross-engine measurement)
- Bucket: gpu-memory. The offload optimum is interior not maximal: near capacity limits, deliberately keeping layers on cpu beats forcing everything onto gpu because pcie migration bandwidth caps paging at 15 gb/s. The all-or-nothing instinct is wrong — there is a computable split point. Matches the kv-offload critical-ratio evidence: offload decisions are bandwidth arithmetic, not ideology.
