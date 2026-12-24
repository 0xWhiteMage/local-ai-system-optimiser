# Wave: entry 1186 (2026-12-24)

## 1186. hugetlb-backed weight loading recovers 1.75 gb of vmemmap metadata on 128gb systems — llama.cpp pr 21821 — https://github.com/ggml-org/llama.cpp/pull/21821
- Grade: B+ (merged upstream feature with quantified real-world case)
- Bucket: memory-overhead. HugeTLB-backed model loading's primary benefit is NOT TLB speed but vmemmap reclamation: HVO frees per-4KiB struct-page metadata within hugepages — 1.75 GiB recovered on a 128 GiB system, enough to turn a tight-ceiling workload from OOM into working. Transparent hugepages CANNOT provide this because the struct-page array stays intact — the THP/HugeTLB distinction is memory-relevant, not just performance-relevant.
