# Wave: entry 4599 (2026-12-26)

## 4599. latent fragmentation persists despite the freeing and coalescing of hundreds of gigabytes of memory because scattered base pages prevent contiguous region formation making anti-fragmentation require explicit page placement — measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A- (dissertation measurement, production-derived)
- Bucket: linux-memory. The fragmentation irreversibility deepened: even massive freeing cannot restore contiguity because individual scattered pages pin regions making fragmentation effectively permanent once formed — latent fragmentation permanent. Freeing insufficient. Prevention only.
