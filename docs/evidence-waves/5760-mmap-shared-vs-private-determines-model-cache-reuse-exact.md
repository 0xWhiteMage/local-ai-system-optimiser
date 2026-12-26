# Wave: entry 5760 (2026-12-26)

## 5760. mmap with map private forces fresh model loading on every run while map shared preserves page cache reuse making the mmap flag choice the difference between cached and uncached model loading — upstream maintainer fix — https://github.com/ggerganov/llama.cpp/pull/2204

- Grade: B+ (upstream maintainer)
- Bucket: engine-evidence. Mmap flag semantics control model reload behaviour: shared versus private mapping decides cache reuse making loading performance flag dependent — upstream documented.
