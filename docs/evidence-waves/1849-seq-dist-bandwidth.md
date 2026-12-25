# Wave: entry 1849 (2026-12-25)

## 1849. attention decode kernels achieve only 28-73 percent bandwidth utilization depending on sequence length distribution — skewed distributions waste half the bandwidth through load imbalance — flashinfer measurement — https://arxiv.org/pdf/2501.01005v2
- Grade: A- (systematic kernel measurement)
- Bucket: hardware-reality. The bandwidth ceiling is workload-shape-dependent even inside optimized kernels: uniform sequences hit 70%+ while skewed realistic distributions drop toward half. Tile size selection and scheduling determine utilization more than the memory system — meaning decode bandwidth measurements on synthetic uniform workloads overstate what production-shaped traffic achieves. Another layer of the synthetic-versus-production measurement gap.
