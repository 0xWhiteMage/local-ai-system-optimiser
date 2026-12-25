# Wave: entry 1790 (2026-12-25)

## 1790. redis used 69 percent more memory and mongodb 23 percent more under greedy hugepage promotion in osdi measurement — memory bloat makes production usage unpredictable because it depends on fragmentation state — ingens — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf
- Grade: A (peer-reviewed seminal measurement)
- Bucket: memory-management. The original bloat evidence: hugepage memory amplification makes application memory usage a function of system fragmentation history rather than application behavior — capacity planning becomes non-deterministic. Another reason THP always is correctly experimental: it couples your memory footprint to the machine's fragmentation lifecycle.
