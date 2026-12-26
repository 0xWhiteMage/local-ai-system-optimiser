# Wave: entry 2888 (2026-12-26)

## 2888. pytorch cuda caching allocator fragmentation is allocation-order-dependent: splitting and merging blocks goes wrong depending on sequence — expandable segments fixes some cases especially cuda graph recording but not all — vendor devlog — https://docs.pytorch.org/devlogs/eager/2026-06-01-cuda-caching-allocator/

- Grade: A (vendor documentation)
- Bucket: gpu-memory. The allocator fragmentation mechanics documented by the vendor: free memory can be unusable — enough bytes exist but not in servable arrangement, and whether that happens depends on allocation history. Disaggregated serving's per-batch-size cuda graphs interacting with shared pools is a named failure mode. Fragmentation is a sequence-dependent outcome, so static memory budgeting cannot guarantee anything.
