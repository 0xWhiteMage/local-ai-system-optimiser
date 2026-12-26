# Wave: entry 2990 (2026-12-26)

## 2990. naively replacing traditional io interfaces with io_uring does not necessarily yield performance benefits: gains depend on workload and system conditions — postgresql integration yields 14 percent only when guidelines followed — vldb measurement — https://www.vldb.org/pvldb/vol19/p2317-jasny.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: storage. The interface-myth correction: io_uring is not automatically faster — syscall batching pays off only when io cost dominates and cpu is the constraint. Even modern kernel interfaces are conditional optimizations with measurable crossover conditions. Validates interface-selection guidance over interface hype: the envelope model determines the win before implementation.
