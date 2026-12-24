# Wave: entry 1279 (2026-12-24)

## 1279. mmap loading does not affect runtime inference speed; three of eight models load slower with mmap — optmlx controlled comparison — https://atomgradient.github.io/OptMLX/paper.pdf
- Grade: B+ (controlled eight-variant comparison, three runs each)
- Bucket: mmap-memory. Zero-copy mmap versus pread loading measured on MLX: generation throughput identical within noise (<3%) across all eight model variants — loading method is a startup concern only, never a runtime one. And mmap is not universally faster even at startup: three of eight models loaded slower, with one 20.65x outlier driven by a pathological pread pattern. Loading-path benefits are file-layout dependent.
