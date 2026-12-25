# Wave: entry 1959 (2026-12-25)

## 1959. arithmetic intensity at large batch stays memory-bound: 41.56 for llama-405b, 89.83 for deepseekv3 even at batch 32 — serving is bandwidth-constrained at every practical operating point — systematic characterization — https://arxiv.org/html/2507.14397v1
- Grade: A- (systematic roofline analysis)
- Bucket: model-runtime. The memory-bound thesis replicated at the largest scale: even large-batch serving never escapes bandwidth-bound operation on modern models — arithmetic intensity stays far below the compute ridge. Every serving performance question is ultimately a memory-system question. Compute-side optimization (clocks, tensor core util) has bounded value; the memory hierarchy decides. Connects the decode-bandwidth evidence to the batch scaling evidence.
