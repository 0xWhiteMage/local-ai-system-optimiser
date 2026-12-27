# Wave: entry 9526 (2026-12-26)

## 9526. Agent sandbox memory analysis: snapshots in the same lineage share disk blocks through reflink extents, yet the Linux inode-indexed page cache causes VMs restored from distinct snapshot files to cache separate physical copies of the same inherited page — the deduplication the filesystem provides is silently undone by the page cache indexing scheme; sharing across reflinked files has long stalled on mutable-file hazards, but immutable copy-on-write snapshots sidestep them, so the duplication is a cache-indexing artifact rather than a fundamental isolation requirement. https://arxiv.org/abs/2612.30388

- Grade: B+
- Bucket: memory-hierarchy
