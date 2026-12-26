# Wave: entry 5370 (2026-12-26)

## 5370. safetensors always memory maps making loading peak memory twice the model size on unified memory devices because page cache and device copy share one pool causing oom well before the hardware limit — upstream issue — https://github.com/safetensors/safetensors/issues/758

- Grade: B+ (upstream issue with mechanism analysis)
- Bucket: gb10. HIGH VALUE the loading memory doubling: unified memory systems pay double for mmap loading making streaming loading the correct design — documented. explains part of the gb10 mmap inversion.
