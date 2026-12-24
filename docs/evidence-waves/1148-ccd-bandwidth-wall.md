# Wave: entry 1148 (2026-12-24)

## 1148. 9800x3d single-ccd bandwidth wall: stream triad peaks 53 gb/s at 4 threads and declines past it — kr4ckhe4d controlled re-measurement — https://github.com/kr4ckhe4d/local-llm-benchmarks/blob/main/ddr5-9800x3d.md
- Grade: B+ (clean controlled experiment: only CPU+RAM changed, GPU/ROCm/build/files byte-identical, kernel the one caveat)
- Bucket: bandwidth-reality. Dual-channel DDR5-6000 theoretical 96 GB/s but measured peaks at 53.0 GB/s (55%) at 4 threads and declines with more — the single-CCD GMI link to the IO die saturates before the memory does. Faster DIMMs cannot help single-CCD Ryzen: the interconnect, not the RAM, is the ceiling. An exemplary controlled-upgrade measurement.
