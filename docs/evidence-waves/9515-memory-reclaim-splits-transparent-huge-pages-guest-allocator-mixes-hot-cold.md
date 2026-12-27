# Wave: entry 9515 (2026-12-26)

## 9515. Agent MicroVM memory-reclamation analysis: the guest allocator places the nearly-idle harness and short-lived tool allocations on the same physical pages, so host reclamation either selects the wrong pages, fixes incorrect capacity, or partially reclaims a huge page — splitting the transparent huge page and destroying its contiguity benefit for everything else on it; access-frequency-based inference cannot recover phase intent because the allocator never knew it. Memory reclamation interacts destructively with THP unless allocation is phase-aware, direct evidence that THP benefit depends on allocation layout not just enablement. https://arxiv.org/abs/2609.40082

- Grade: A-
- Bucket: memory-hierarchy
