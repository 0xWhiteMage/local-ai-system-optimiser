# Wave: entry 4229 (2026-12-26)

## 4229. 71-94 percent of 1gb page allocations fail due to lack of contiguous physical memory even during promotion: fragmentation makes largest hugepages nearly impossible to allocate on production systems — measurement — https://arxiv.org/abs/2011.12092

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The fragmentation severity quantified: the vast majority of 1gb hugepage allocations fail making the largest page size effectively unusable on fragmented systems — fragmentation blocks hugepages. Contiguity is gone. Large pages are rare.
