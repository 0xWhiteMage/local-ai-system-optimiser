# Wave: entry 1174 (2026-12-24)

## 1174. cuda caching allocator fragmentation is allocation-order dependent; expandable segments fixes only some types — pytorch devlog — https://docs.pytorch.org/devlogs/eager/2026-06-01-cuda-caching-allocator/
- Grade: A (vendor engineering documentation)
- Bucket: memory-fragmentation. PyTorch's own allocator documentation: fragmentation arises from block splitting/merging going wrong in ways that depend on allocation order — OOM can occur with technically-enough free memory; expandable_segments fixes CUDA-graph-related fragmentation but not all types. Vendor-level confirmation that GPU memory fragmentation is a real failure mode with partial mitigations — engine-owned but operationally relevant to serving capacity planning.
