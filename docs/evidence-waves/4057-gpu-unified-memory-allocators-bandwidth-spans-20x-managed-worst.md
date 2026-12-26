# Wave: entry 4057 (2026-12-26)

## 4057. unified memory allocator choice determines bandwidth spanning 20x on mi300a: hipmalloc achieves 3.5 tb/s while managed static variables reach only 103 gb/s — allocation api is a bandwidth decision — measurement — https://arxiv.org/abs/2508.12743

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The allocator bandwidth spectrum quantified on unified memory: allocation mechanism determines achieved bandwidth more than hardware does making allocation api selection a first-order performance decision — memory performance is allocation-path-dependent. Allocation is bandwidth selection. Unified memory is api-sensitive.
