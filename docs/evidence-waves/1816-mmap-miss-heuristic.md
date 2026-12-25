# Wave: entry 1816 (2026-12-25)

## 1816. kernel readahead silently disables itself for mmap'd executables after 100 page cache misses — the mmap_miss heuristic caps large-folio readahead, patched to 50 percent faster cold faults — kernel development evidence — https://lwn.net/Articles/1066175/
- Grade: A- (kernel development with benchmarks)
- Bucket: io-storage. Mechanism insight directly relevant to model loading: the kernel's readahead-usefulness heuristic can silently turn off prefetching for exactly the large mmap'd files inference depends on. Cold fault 83.4 to 41.3ms and random 76 to 58.3ms from fixing the accounting — the heuristic was mismeasuring its own success. Explains part of the model-load variance across kernel versions independent of hardware.
