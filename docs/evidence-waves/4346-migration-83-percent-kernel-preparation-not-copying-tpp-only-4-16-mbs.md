# Wave: entry 4346 (2026-12-26)

## 4346. over 83 percent of 4kb page migration time is kernel preparation not data copying and fault-based migration achieves only 4-16 mb/s: memory migration is kernel-bookkeeping-dominated — measurement — https://sc26.supercomputing.org/proceedings/papers/paper_files/pap550s4-file2.pdf

- Grade: A- (peer-reviewed measurement, SC26)
- Bucket: linux-memory. The migration cost decomposition replicated: kernel bookkeeping dominates migration time making memory movement structurally slow regardless of bandwidth — preparation dominates. Copying is minor. Migration is expensive.
