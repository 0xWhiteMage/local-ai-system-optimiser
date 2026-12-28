# Wave: entry 9841 (2026-12-26)

## 9841. Specter measurement for single-GPU MoE inference with host offloading: data-dependent routing keeps expert transfers on the critical path creating a severe PCIe bottleneck, but a lightweight quantized draft model preserves high-fidelity expert activation patterns accurately enough to provide multi-step lookahead over future expert usage — speculation about routing, not just tokens — achieving average 1.50x and up to 1.88x TPOT speedup over state of the art. Expert movement can be predicted because routing decisions are correlated across tokens: the I/O bottleneck is a scheduling failure, not a bandwidth constant. The draft model serves double duty — speculation target and routing oracle — so the quantization cost of the draft is repaid twice. Memory-constrained commodity hardware can run MoE models beyond GPU capacity when transfer organization is treated as a prediction problem. https://arxiv.org/abs/2511.14102

- Grade: A-
- Bucket: memory-hierarchy
