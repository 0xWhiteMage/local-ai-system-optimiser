# Wave: entry 5371 (2026-12-26)

## 5371. mmap loading is free on discrete gpu systems because page cache and vram are separate pools but costly on unified memory making loading strategy topology dependent — upstream analysis — https://github.com/safetensors/safetensors/issues/758

- Grade: B+ (mechanism analysis)
- Bucket: gb10. The topology dependent loading: mmap advice inverts between discrete and unified memory making platform detection the loading decision input — documented.
