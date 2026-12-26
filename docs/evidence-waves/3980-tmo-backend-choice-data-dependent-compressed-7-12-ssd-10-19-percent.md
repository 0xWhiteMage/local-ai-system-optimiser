# Wave: entry 3980 (2026-12-26)

## 3980. memory offload backend choice is data-dependent: compressed memory saves 7-12 percent for compressible applications while ssd backend saves 10-19 percent for incompressible ones across meta production fleet — measurement — https://dl.acm.org/doi/10.1145/3746651

- Grade: A+ (production fleet measurement)
- Bucket: linux-memory. The offload backend complementarity quantified: data compressibility determines which tier pays making backend selection a workload property — compression is not universally superior to direct ssd offload. Tiering infrastructure needs both paths. Memory savings are data-shaped.
