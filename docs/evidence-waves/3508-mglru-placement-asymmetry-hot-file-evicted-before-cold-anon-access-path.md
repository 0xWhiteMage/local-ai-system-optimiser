# Wave: entry 3508 (2026-12-26)

## 3508. mglru assigns anonymous pages to the youngest generation and file pages to older generations based on access path not hotness: hot file pages are evicted before cold anonymous pages inverting the intended reclaim order — measurement — https://dl.acm.org/doi/10.1145/3828523.3857058

- Grade: A- (production-scale kernel measurement)
- Bucket: linux-memory. The mglru structural inversion documented: faulted-in memory is generationally privileged over read-in memory regardless of actual use — executable and library pages get sacrificed while idle anonymous memory is shielded. For inference this is doubly wrong: mmap-backed model weights are exactly the hot file pages being evicted. Explains mmap model-loading degradation under pressure.
