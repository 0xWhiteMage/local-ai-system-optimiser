# Wave: entry 1722 (2026-12-24)

## 1722. vllm worker cpu memory leak: c10 alloc_cpu bypasses python's gc counter so tensors accumulate invisibly, and rpc deserialization holds one extra batch alive per iteration — measured root cause — https://github.com/vllm-project/vllm/pull/45248
- Grade: A- (root-caused with memory profiling)
- Bucket: serving-reliability. The software-aging mechanism found in the 36-hour study has concrete instances: allocator layering defeats garbage collection because Python only sees wrapper objects while C++ holds the real memory. Production serving leaks are structural to the pytorch/python boundary, not bugs in the traditional sense — periodic restart or memory headroom is the correct operational posture, corroborating entry 1689 with mechanism.
