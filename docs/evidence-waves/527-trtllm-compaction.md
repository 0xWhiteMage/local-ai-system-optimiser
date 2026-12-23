# Wave: entries through 527 (2026-12-24)

527. TensorRT-LLM THP compaction stall (A- vendor production incident + fix): madvise-hugepage pools on fragmented hosts enter synchronous direct compaction per fault — population collapses from GB/s to GB/min and the host-wide NVIDIA driver lock stalls all CUDA startups; at 300GB/rank the server could not start at all. Long-running fragmentation + madvise + sync defrag is a measured production trap
