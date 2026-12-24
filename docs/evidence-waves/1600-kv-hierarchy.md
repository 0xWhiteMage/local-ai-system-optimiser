# Wave: entry 1600 (2026-12-24)

## 1600. kv cache offload vs recompute is a measurable operating point: gpu-resident beats cpu-offload beats recompute, and the crossover depends on prompt length and pcie bandwidth — offload characterization — https://atlarge-research.com/pdfs/phan2025isp.pdf
- Grade: B+ (systematic measurement)
- Bucket: serving-memory. The KV-cache placement hierarchy is measured, not assumed: GPU-resident cache is best, CPU offload second, recomputation worst — but margins move with prompt length and transfer bandwidth. Every token costs 122KiB of KV for a 3B model: capacity arithmetic determines when offloading activates at all. Operators sizing GPU memory for serving are sizing KV capacity, not model capacity.
