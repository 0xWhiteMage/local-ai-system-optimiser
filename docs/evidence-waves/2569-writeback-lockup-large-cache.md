# Wave: entry 2569 (2026-12-25)

## 2569. writeback cache lockups direct consequence of large cache plus inode locking during writeback: unwanted pauses structural — analysis — https://hdl.handle.net/2117/329616
- Grade: B (analysis)
- Bucket: storage-io. The writeback stall mechanism: large page cache enables accumulating huge dirty volumes, inode locks during writeback create pauses proportional to cache size. Large memory systems are more exposed to writeback stalls — the resource intended to help creates the pathology. Supports the cache-is-not-free evidence in the writeback regime.
