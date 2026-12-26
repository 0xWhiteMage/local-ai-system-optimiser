# Wave: entry 3799 (2026-12-26)

## 3799. file cache usage on otherwise idle machines reduces memory contiguity: 15 percent of large machines with ample free memory had low contiguity — fragmentation comes from ordinary operation — measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A- (production fleet measurement)
- Bucket: linux-memory. The fragmentation causality broadened: it is not pressure alone but ordinary file caching that fragments memory on idle systems — contiguity loss is a side effect of the page cache doing its job. Hugepage-unfriendly layout is the default outcome of normal linux operation. Prevention requires contiguity-aware allocation not just headroom.
