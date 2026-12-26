# Wave: entry 3360 (2026-12-26)

## 3360. default mmap is slower than read for sequential file access: 11 percent of total time in page fault handling plus huge tlb miss differences — populate-mmap matches read — measurement — https://www.usenix.org/system/files/conference/hotstorage17/hotstorage17-paper-choi.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The mmap-performance reality documented: memory-mapping is not automatically fast io — fault-driven population serializes page table construction one fault at a time. Only 40 percent of mmap time is actual file access. Explains part of the model-loading cost structure: the mmap loader pays fault and tlb overhead invisible in bandwidth calculations.
