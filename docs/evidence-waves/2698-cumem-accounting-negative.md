# Wave: entry 2698 (2026-12-26)

## 2698. cumem allocator accounting error makes non-torch memory go negative: unmap-and-release bypasses pytorch tracking inflating memory reserved — kv cache over-allocated then oom on large models — upstream analysis — https://github.com/vllm-project/vllm/pull/45508

- Grade: B+ (upstream analysis)
- Bucket: gpu-memory. The measurement-error cascade: one allocator bypassing another's tracking produces negative non-torch memory, which underestimates non-kv memory, which over-allocates KV cache, which OOMs — a four-step error propagation through accounting layers. Only driver-level mem_get_info is trustworthy because it measures physical memory regardless of allocator. Validates the doctor's emphasis on driver-reported memory over runtime-reported memory.
