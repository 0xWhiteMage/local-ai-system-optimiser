# Wave: entry 1623 (2026-12-24)

## 1623. context switch cost is cache-footprint dependent: 4 microseconds when the working set fits cache, 203 microseconds when it does not — indirect costs dominate direct — context switch quantification — https://www.cs.rochester.edu/~kshen/papers/expcs2007.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: scheduling. The true context-switch cost is not the microseconds of register saving: indirect cache-and-TLB destruction dominates, scaling 50x with the evicted working set. Implication for inference serving: context-switch frequency matters most exactly when working sets are large — i.e., precisely the memory-bound decode regime. Scheduler overhead cannot be estimated without knowing cache footprints; yet another reason co-location interference is relational.
