# Wave: entry 2793 (2026-12-26)

## 2793. kv cache eviction budgets should not be uniform across attention heads: head-wise adaptive allocation improves quality at same budget — theoretical loss bound plus evaluation — neurips — https://proceedings.neurips.cc/paper_files/paper/2025/file/a40ff56daab9f4808b1e18350c8a11ce-Paper-Conference.pdf

- Grade: A- (peer-reviewed)
- Bucket: kv-cache. Eviction is head-heterogeneous: attention heads have unique patterns so uniform compression budgets waste quality on some heads and under-compress others. The cache-eviction design space is per-head — meaning simple global eviction policies leave measurable quality on the table at any given memory budget.
