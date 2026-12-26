# Wave: entry 3960 (2026-12-26)

## 3960. gb10 mmap fault bandwidth is 0.67 gb/s single-threaded rising to 8.32 at 32 threads but madv_random collapses it to 0.02-0.48 gb/s: readahead is load-bearing for mmap model loading — measurement — https://arxiv.org/abs/2612.15161

- Grade: A- (controlled measurement on target hardware)
- Bucket: linux-io. The mmap loading mechanics quantified on gb10: fault-driven loading is slow even parallel and catastrophically slow without readahead — access pattern hints made for databases invert for model loading. Madvise choices have 50x consequences. Model loading io is readahead-dependent.
