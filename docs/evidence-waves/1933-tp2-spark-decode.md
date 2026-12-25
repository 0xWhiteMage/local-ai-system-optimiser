# Wave: entry 1933 (2026-12-25)

## 1933. tp2 reduces decode latency to 0.52-0.73x of one spark across 13 checkpoints; pp2 leaves it unchanged: memory-bandwidth parallelism beats compute parallelism for decode on gb10 — cross-checkpoint measurement — https://arxiv.org/abs/2611.20289
- Grade: A (target hardware, systematic cross-checkpoint)
- Bucket: distributed-inference. The spark-cluster decode result replicated comprehensively: halving per-node weight traffic via tp is worth nearly 2x decode on dense models because decode is bandwidth-bound — the speedup comes from the memory system, not the compute. Pipeline parallelism does nothing for single-request latency. Quantization reduces the tp benefit because less bandwidth is saved. The roofline model predicts the outcome — mechanistic understanding confirmed.
