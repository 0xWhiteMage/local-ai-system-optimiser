# Wave: entry 4637 (2026-12-26)

## 4637. pytorch memory fragmentation reaches 29.5 percent with recomputation and 57.7 percent for mobilenet versus 0.53 percent without recomputation making allocator fragmentation training-pattern-dependent — measurement — https://doi.org/10.1145/3652024.3665508

- Grade: B+ (controlled measurement)
- Bucket: serving. The allocator fragmentation variance exact: fragmentation is not a constant but a function of allocation pattern ranging 100x making memory headroom requirements workload-specific — fragmentation 0.5 to 58 percent. Pattern-dependent. 100x range.
