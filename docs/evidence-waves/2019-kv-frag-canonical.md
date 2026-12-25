# Wave: entry 2019 (2026-12-25)

## 2019. pre-pagedattention serving wasted 60-80 percent of kv memory: only 20.4-38.2 percent of allocated cache stored actual token states — the canonical fragmentation measurement — vllm paper — https://arxiv.org/abs/2309.06180
- Grade: A (peer-reviewed, field-defining measurement)
- Bucket: kv-cache. The canonical numbers behind the paging revolution: contiguous pre-allocation wasted most of gpu memory to internal and external fragmentation. Historical anchoring for the capacity-cliff evidence — memory efficiency in serving is primarily an allocator-design question, settled inside engines. Reinforces the pattern that the big wins live in engine design, not os tuning.
