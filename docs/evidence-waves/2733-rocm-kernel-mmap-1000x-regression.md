# Wave: entry 2733 (2026-12-26)

## 2733. kernel 7.0.12 regression: mmap-backed tensor dma 1000x slower than heap-backed on rdna4 — 63s per 100 tensors versus 1.79s heap, sdxl inference 9s to 388s — reproducible cross-system upstream report — https://github.com/ROCm/ROCm/issues/6358

- Grade: B+ (upstream reproducible regression, root-caused)
- Bucket: amd-driver. The kernel-version roulette quantified at maximum severity: a point release changed the mmap-to-gpu dma path cost by three orders of magnitude — and iteration speed during generation was identical, so the entire regression hid in the loading path where casual benchmarking never looks. Reproducible across two gpu generations, fixed immediately by booting back. Validates the measurement-before/after-any-kernel-update posture: kernel updates are silent performance events in either direction, and the affected path can be one inference dashboards do not measure.
