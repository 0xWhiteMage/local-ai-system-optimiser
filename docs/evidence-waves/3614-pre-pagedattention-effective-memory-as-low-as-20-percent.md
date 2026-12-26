# Wave: entry 3614 (2026-12-26)

## 3614. contiguous pre-allocation systems waste so much memory on reservation internal fragmentation and external fragmentation that effective memory utilization falls as low as 20.4 percent — measurement — https://dl.acm.org/doi/10.1145/3600006.3613165

- Grade: A+ (peer-reviewed measurement)
- Bucket: kv-cache. The pre-vllm waste magnitude documented: four-fifths of gpu memory was stranded by allocation policy before paging — the largest single serving improvement in the field history was a memory-management change not a kernel or hardware change. Memory management is the primary serving efficiency variable. Validates the engine-owned-finds pattern.
