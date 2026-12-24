# Wave: entry 1179 (2026-12-24)

## 1179. cpu inference bandwidth wall quantified: ddr5 700-800 gb/s of 825 peak versus h20 2 tb/s of 4.0 — realized ratio matches the gemm gap exactly — Chorus ACM — https://doi.org/10.1145/3828523.3857065
- Grade: A (peer-reviewed, controlled platform comparison with kernel-level profiling)
- Bucket: bandwidth-reality. At batch 1 every projection is arithmetic-intensity-1: DDR5 sustains 700-800 GB/s of 825 peak versus H20's 2 TB/s of 4.0 — the 2.5-2.9x realized-bandwidth ratio exactly matches the observed 2.6-2.7x GEMM gap, despite AMX holding a 2.1x theoretical compute advantage. Compute advantage is irrelevant when bandwidth binds: the definitive quantification of the CPU inference bandwidth wall.
