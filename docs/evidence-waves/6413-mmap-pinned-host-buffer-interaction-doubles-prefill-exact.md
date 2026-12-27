# Wave: entry 6413 (2026-12-26)

## 6413. upstream pull request measurement finds combining memory mapping with explicit pinned host buffers for cpu resident experts doubling prefill throughput on multi gpu systems confirming mmap performance is interaction dependent not universally harmful — upstream measurement — https://github.com/ggml-org/llama.cpp/pull/28223

- Grade: B+ (upstream controlled measurement)
- Bucket: linux-evidence. Mmap evidence nuanced: pinned host memory plus mmap interactions can dominate the simple unified pool duplication story making mmap verdicts configuration dependent — memory mapping evidence.
