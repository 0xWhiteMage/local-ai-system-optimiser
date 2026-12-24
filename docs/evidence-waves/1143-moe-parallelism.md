# Wave: entry 1143 (2026-12-24)

## 1143. moe parallelism controlled comparison: ep 85-102 percent of tp throughput, concurrency matters more than parallelism choice — IEEE SIEDS — https://doi.org/10.1109/sieds69358.2026.11540265
- Grade: A (peer-reviewed controlled comparison on A100s with vLLM)
- Bucket: parallelism. Controlled MoE serving comparison: expert parallelism achieves 85-102% of tensor-parallel throughput depending on expert count (matching or exceeding for 60-64-expert models), naive TP+EP hybrid underperforms both — and request concurrency has a larger throughput impact than the parallelism choice itself. Deployment guidance: EP is a strong default for large-expert models.
