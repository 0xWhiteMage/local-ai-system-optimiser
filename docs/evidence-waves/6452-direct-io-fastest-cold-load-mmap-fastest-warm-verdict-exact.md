# Wave: entry 6452 (2026-12-26)

## 6452. controlled cross system measurement finds direct io loading models 3x faster than mmap cold and 6x faster than no mmap while mmap wins warm making the optimal loading mode cache state dependent — controlled measurement — https://github.com/ggerganov/llama.cpp/pull/7420

- Grade: B+ (controlled measurement)
- Bucket: linux-evidence. Model loading evidence exact: direct io versus mmap is a cache state tradeoff not a universal verdict making loading recommendations dependent on reuse patterns — memory mapping evidence.
