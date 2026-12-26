# Wave: entry 4350 (2026-12-26)

## 4350. mglru exhibits imbalanced reclaim at production scale starving file cache in favor of anonymous memory with per-memcg active aging correcting residency across server and android workloads — measurement — https://doi.org/10.1145/3828523.3857058

- Grade: A (production measurement, SIGOPS)
- Bucket: linux-memory. The mglru imbalance documented at production scale: generational reclamation is biased against file cache making mmap-backed model weights structurally vulnerable — file cache loses. Aging fixes. Kernel defaults imperfect.
