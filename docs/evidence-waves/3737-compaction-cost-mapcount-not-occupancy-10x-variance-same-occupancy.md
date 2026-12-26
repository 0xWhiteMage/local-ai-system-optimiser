# Wave: entry 3737 (2026-12-26)

## 3737. memory compaction cost varies 10x for blocks of identical occupancy depending on how many mappings each page has: unmapping dominates so occupancy-based policies misorder candidates — measurement — https://arxiv.org/abs/2612.26051

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The compaction cost structure documented: pte manipulation and unmapping consume more time than copying so dense blocks are not necessarily expensive — the kernel's victim selection uses the wrong cost signal. Shared pages cost more to migrate than private ones independent of count. Compaction efficiency is policy-fixable.
