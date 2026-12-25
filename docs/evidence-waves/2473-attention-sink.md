# Wave: entry 2473 (2026-12-25)

## 2473. attention sink phenomenon: initial tokens absorb attention mass enabling windowed streaming — keeping initial kv recovers window attention performance — iclr — https://proceedings.iclr.cc/paper_files/paper/2024/file/5e5fd18f863cbe6d8ae392a93fd271c9-Paper-Conference.pdf
- Grade: A (iclr peer-reviewed)
- Bucket: inference-architecture. The mechanistic explanation connecting eviction evidence: attention concentrates on initial tokens regardless of semantic importance — which is why eviction heuristics must preserve them. Explains both why kv compression can work and why naive windowing fails. Streaming configurations exploit the sink: memory cost bounded while quality holds — an engine-level optimization with measured 22.2x speedup over recomputation.
