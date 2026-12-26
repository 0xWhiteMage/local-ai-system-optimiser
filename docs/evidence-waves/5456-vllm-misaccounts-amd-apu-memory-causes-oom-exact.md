# Wave: entry 5456 (2026-12-26)

## 5456. vllm treats amd apus as discrete gpus trusting hip memory reports that ignore host pressure making it size kv cache for memory that does not exist ending in oom kills — engine bug documentation — https://github.com/vllm-project/vllm/pull/54776

- Grade: B+ (engine bug documentation)
- Bucket: amd-evidence. The unified memory accounting bug: gpu memory queries lie on integrated architectures because they ignore host pressure making capacity decisions require os level memory awareness — documented. relevant to amdmem design.
