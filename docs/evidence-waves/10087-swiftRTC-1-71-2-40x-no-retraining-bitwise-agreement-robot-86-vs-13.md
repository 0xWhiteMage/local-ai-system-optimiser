# Wave: entry 10087 (2026-12-26)

## 10087. Inference-acceleration measurement across four world-action-model families on RTX PRO 6000 and H800: restricting attention backpropagation to action queries, identifying action-independent context, and overlapping the next video step with the current action update accelerates CUDA-graph-optimized real-time chunking by 1.71-2.40x WITHOUT retraining, with bitwise agreement in deterministic FP32 reference tests. On a physical dual-arm robot at 30Hz, the accelerated pipeline achieves 86.7 percent conveyor-grasping success versus 53.3 for naive asynchronous execution and 13.3 for inference-time chunking on the same checkpoint. Latency structure is a correctness property in real-time control: the same weights succeed or fail depending on pipeline overlap, and a 6.5x success spread across scheduling choices dwarfs most model-quality differences. Consumer-relevant evidence that careful scheduling of existing computation — not more compute — is the binding constraint at interactive rates. Bitwise-identical outputs prove the speedup is pure systems, not approximation. https://arxiv.org/abs/2612.39884

- Grade: A
- Bucket: memory-hierarchy
