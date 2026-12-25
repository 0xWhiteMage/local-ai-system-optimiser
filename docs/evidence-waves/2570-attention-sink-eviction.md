# Wave: entry 2570 (2026-12-25)

## 2570. attention sink phenomenon: perplexity spikes when initial tokens evicted regardless of their distance, models focus on initial tokens across all layers and heads — iclr measurement — https://proceedings.iclr.cc/paper_files/paper/2024/file/5e5fd18f863cbe6d8ae392a93fd271c9-Paper-Conference.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: inference-architecture. The eviction correctness boundary: initial tokens are structurally privileged — attention softmax denominator depends on them. Any eviction policy that drops initial tokens breaks the model regardless of semantic content. Cache eviction is not purely a memory optimization — it interacts with model mathematics. Engine level knowledge, but explains why naive eviction implementations produce quality collapse.
