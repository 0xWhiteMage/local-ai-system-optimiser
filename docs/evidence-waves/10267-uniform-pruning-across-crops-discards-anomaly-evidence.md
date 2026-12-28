# Wave: entry 10267 (2026-12-26)

## 10267. Industrial anomaly-detection pruning evidence: multimodal models use high-resolution multi-crop inputs and the extra visual tokens substantially increase cost — but uniform pruning across crops may discard anomaly evidence, and shallow attention is affected by positional bias. Redundancy-Aware Budget Allocation estimates the redundancy of each crop and adaptively allocates token budgets across crops for pre-LLM pruning; attention-distilled pruning then selects task-relevant tokens within the LLM. Pruning safety is input-region-conditional: the same token budget means something completely different in a redundant crop vs an evidence-bearing crop — uniform compression treats the input as homogeneous when it is measurably not. Matches the modality-routed attention evidence (10226) and tactile token pruning: compressibility is a measurable per-region property, and compression budgets should follow the measurement rather than the uniform default. Anomaly evidence is by definition the rare high-information region — exactly what uniform pruning sacrifices first. https://arxiv.org/abs/2612.40326

- Grade: A
- Bucket: quantization-compression
