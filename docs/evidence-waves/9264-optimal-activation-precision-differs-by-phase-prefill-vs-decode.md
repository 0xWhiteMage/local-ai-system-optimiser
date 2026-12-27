# Wave: entry 9264 (2026-12-26)

## 9264. Optimal activation precision differs by phase: arithmetic-heavy long prefill wants low-bit activations (W4A4/W8A8) while bandwidth-heavy low-batch decode wants 16-bit activations (W4A16/W8A16) — a shared checkpoint can switch precision per request and between prefill and decode; activation precision is phase-dependent not model-dependent. https://arxiv.org/abs/2611.39201

- Grade: A-
- Bucket: quantization
