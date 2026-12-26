# Wave: entry 3038 (2026-12-26)

## 3038. cudamallocasync loses over 20gb to fragmentation despite driver defragmentation claims: allocator fragmentation persists across every backend — operator measurement — https://github.com/pytorch/pytorch/issues/110194

- Grade: C (operator measurement)
- Bucket: memory-internals. The vendor-defrag failure documented: remapping-based defragmentation does not rescue fragmented pools in practice — fragmentation is structural across allocator designs because free blocks separated by allocations cannot merge. Memory capacity planning must assume fragmentation overhead in every allocator; the answer is workload shape management, not allocator selection.
