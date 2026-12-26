# Wave: entry 5540 (2026-12-26)

## 5540. pytorch caching allocator accumulates monotonically growing reserved memory when allocations scale with batch size because each larger batch strands previous segments with 6.6 gib reserved beyond peak in production — engine bug analysis — https://github.com/vllm-project/vllm/issues/73586

- Grade: B+ (engine bug analysis)
- Bucket: serving-evidence. The allocator growth mechanism: variable sized allocations defeat the caching allocator making memory grow without leak — engine documented. memory sizing must include this overhead.
