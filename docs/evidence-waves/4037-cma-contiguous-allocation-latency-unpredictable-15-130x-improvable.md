# Wave: entry 4037 (2026-12-26)

## 4037. linux contiguous memory allocator exhibits unpredictable slow latency up to 130x worse than reservation approaches: contiguous allocation performance is nondeterministic in production — measurement — https://sigbed.seas.upenn.edu/archives/2016-01/EWiLi15_4.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The contiguous allocation nondeterminism quantified: cma allocation latency varies wildly because it depends on fragmentation state making contiguous memory a tail-latency hazard — large allocations inherit memory geometry chaos. Contiguous memory is unreliable. Allocation performance is state-dependent.
