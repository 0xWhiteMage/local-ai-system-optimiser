# Wave: entry 5662 (2026-12-26)

## 5662. on unified memory mmap model loading double counts memory because file backed page cache and tensor allocations share the same physical pool unlike discrete gpu systems making cached weights directly reduce cuda capacity and pushing systems into oom — vendor forum documented — https://forums.developer.nvidia.com/t/double-memory-use-in-huggingface-qwen3-coder-next/361990/7

- Grade: A- (vendor forum documented)
- Bucket: memory-evidence. The unified mmap double count: page cache and tensor memory overlap on unified memory making effective capacity lower than either alone — vendor documented.
