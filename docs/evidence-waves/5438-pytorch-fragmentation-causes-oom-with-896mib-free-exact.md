# Wave: entry 5438 (2026-12-26)

## 5438. pytorch allocation splitting fragments memory causing out of memory errors with 896 mib technically free because holes are unusable for large requests making fragmentation a real gpu oom cause — documented measurement — https://vidyal.ai/blog/kernel-fusion-cuda-graphs/

- Grade: B+ (documented measurement)
- Bucket: memory-evidence. The gpu fragmentation oom: cached allocator fragmentation kills large allocations despite apparent free memory — documented. fragmentation evidence replicated at the gpu allocator level.
