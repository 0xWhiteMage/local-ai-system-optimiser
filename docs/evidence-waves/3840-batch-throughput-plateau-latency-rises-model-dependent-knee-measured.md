# Wave: entry 3840 (2026-12-26)

## 3840. batch throughput plateaus at 128-256 while per-token latency keeps rising: the saturation knee is model-dependent with some models peaking at 18,500 tokens per second and others at 2,000 — measurement — https://arxiv.org/abs/2512.01644

- Grade: B+ (controlled measurement)
- Bucket: serving. The batch-size arithmetic documented across model families: throughput gains flatten while latency costs continue growing so operating past the knee loses on both axes — the knee position varies 9x across models making universal batch sizing impossible. Capacity planning is model-specific. Batch size is not a free throughput dial.
