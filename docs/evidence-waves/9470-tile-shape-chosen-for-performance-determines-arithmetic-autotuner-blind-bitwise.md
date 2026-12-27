# Wave: entry 9470 (2026-12-26)

## 9470. Kernel bitwise-behavior characterization: the tile shape chosen for performance also determines the arithmetic — floating-point reduction order, partial-sum precision, FMA use, and rounding placement all follow the tiling decision, so performance autotuning silently changes numerical results; autotuners cannot identify which configurations are bitwise equivalent, and preserving a fixed reduction order can cost up to 20%. https://arxiv.org/abs/2609.11356

- Grade: A
- Bucket: correctness
