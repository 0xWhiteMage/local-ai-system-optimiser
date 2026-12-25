# Wave: entry 1998 (2026-12-25)

## 1998. fadvise-dontneed eviction is correct on unified memory but pure loss on discrete gpus: platform-dependent loading strategy worth 2-3.4x load speed — measured in production inference engine — https://github.com/warpfront/hipfire/pull/617
- Grade: B+ (production measurement with mechanism)
- Bucket: storage-io. A clean platform-split measurement: the same page-cache eviction call that prevents memory duplication on unified-memory systems (strix halo class) forces full re-reads on discrete-gpu systems where duplication cost nothing. Loading strategy optimum is computable from the memory architecture — uma versus pcie — replicating the mmap-evidence platform dependence. Also quantifies serial pread at 1.7 gb/s versus 4.5 parallel: io concurrency matters even on fast storage.
