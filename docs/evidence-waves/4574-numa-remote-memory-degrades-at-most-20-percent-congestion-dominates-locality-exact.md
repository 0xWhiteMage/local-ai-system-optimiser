# Wave: entry 4574 (2026-12-26)

## 4574. performance degrades by at most 20 percent even when all memory requests are remote in single-threaded uncontended execution while multi-threaded congestion effects dominate making memory-controller congestion not locality the primary numa cost — measurement — https://dl.acm.org/doi/pdf/10.1145/2814328

- Grade: A- (peer-reviewed measurement, ACM Queue)
- Bucket: linux-memory. The numa cost decomposition classic: wire-delay locality penalty is bounded at 20 percent while congestion costs dominate making traffic management not locality the correct optimization target — locality bounded 20 percent. Congestion dominates. NUMA guidance revision.
