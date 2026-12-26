# Wave: entry 4749 (2026-12-26)

## 4749. allocating and zeroing a huge page costs about a million cycles in the best case so promotion regresses performance whenever it averts less than a million cycles of tlb misses but the kernel does not account for this — measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A- (dissertation measurement, Wisconsin)
- Bucket: linux-memory. The promotion break-even exact: hugepage promotion is a bet costing 500 microseconds upfront repaid only by sufficiently many future tlb misses making greedy promotion wrong for short-lived or sparse access — million-cycle bet. kernel blind. cost-model needed.
