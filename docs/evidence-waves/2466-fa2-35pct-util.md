# Wave: entry 2466 (2026-12-25)

## 2466. flash attention 2 achieves only 35 percent utilization on h100: even state of the art kernels underutilize hardware — generation specific optimization required — neurips — https://proceedings.neurips.cc/paper_files/paper/2024/file/7ede97c3e082c6df10a8d6103a2eebd2-Paper-Conference.pdf
- Grade: A (neurips peer-reviewed)
- Bucket: inference-architecture. The kernel-hardware gap quantified: the best attention kernel of its generation used barely a third of the hardware. Kernel quality is generation-specific — optimization for one architecture underutilizes the next. Explains engine-version sensitivity: inference performance tracks kernel development more than hardware capability. Users benefit from engine upgrades because kernels improve, not because hardware changes.
