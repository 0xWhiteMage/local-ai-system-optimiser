# Wave: entry 5960 (2026-12-26)

## 5960. user measurement finds mmap with map hugetlb giving 10x loading speedup for 377gb models on cpu only systems making the mmap verdict page granularity dependent with hugepages transforming fault driven loading economics — reproducible user measurement — https://github.com/ggml-org/llama.cpp/issues/12444

- Grade: C+ (reproducible user measurement)
- Bucket: measurement-evidence. Mmap verdict balancing evidence: hugepage backed mmap transforms loading for enormous models making the pathology specific to 4k fault granularity not mmap itself — mmap evidence nuanced further.
