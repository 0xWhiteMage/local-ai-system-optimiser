# Wave: entry 9808 (2026-12-26)

## 9808. Measured end-to-end latency decomposition across fusion-diagnostics and x-ray pulse-characterization workloads on a statically-scheduled LPU+FPGA inference pipeline: data movement can dominate the inference-accelerator execution time itself, and kernel-bypass networking plus low-precision I/O reduce both overall latency and timing variability with negligible numerical loss, spanning approximately 10-220us end-to-end at batch size one. Accelerator-centric benchmarking mislocates the bottleneck: the compute engine is not the latency budget when the pipeline is real. Optimising kernels while feeding them through stock networking leaves the dominant term untouched — measurement must be end-to-end at the deployment batch size, and batch-1 streaming is the regime where the movement-versus-compute inversion is sharpest. https://arxiv.org/abs/2612.37577

- Grade: A-
- Bucket: measurement-validity
