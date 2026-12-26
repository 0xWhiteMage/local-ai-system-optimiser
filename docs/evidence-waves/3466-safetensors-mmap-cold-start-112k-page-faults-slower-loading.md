# Wave: entry 3466 (2026-12-26)

## 3466. mmap-based safetensors loading incurs 112 thousand page faults on cold start for a 7b model making it 4.7x slower than optimized loading despite avoiding explicit copies — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/osdi24-fu.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. The mmap loading fault-storm quantified: lazy population converts loading bandwidth into millions of individual kernel round-trips — the mechanism behind the mmap page-reloading cost. Model loading performance is fault-path performance. Explains why cold-start optimization is cpu-bound not storage-bound.
