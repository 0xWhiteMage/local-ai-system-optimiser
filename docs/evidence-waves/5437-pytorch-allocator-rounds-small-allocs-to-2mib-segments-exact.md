# Wave: entry 5437 (2026-12-26)

## 5437. pytorch caching allocator rounds small allocations into 2 mib segments and reserves more than allocated making nvidia-smi memory readings structurally higher than live tensor bytes — documented measurement — https://vidyal.ai/blog/kernel-fusion-cuda-graphs/

- Grade: B+ (documented measurement)
- Bucket: memory-evidence. The allocator accounting gap: reserved memory exceeds live memory by design making gpu memory metrics misleading without allocator awareness — documented.
