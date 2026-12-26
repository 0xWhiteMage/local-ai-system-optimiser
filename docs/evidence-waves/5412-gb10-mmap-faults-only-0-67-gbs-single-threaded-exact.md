# Wave: entry 5412 (2026-12-26)

## 5412. gb10 mmap fault bandwidth is only 0.67 gb/s single threaded rising to 8.32 at 32 threads and collapsing to 0.02 with madv random making mmap model loading catastrophically slow — controlled microbenchmarks — https://arxiv.org/html/2612.15161

- Grade: A- (controlled microbenchmarks)
- Bucket: gb10. The mmap path bandwidth exact: fault driven loading is 30-300x slower than sequential reads making mmap the wrong loading strategy on gb10 — measured. hardens the mmap inversion finding.
