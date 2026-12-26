# Wave: entry 3551 (2026-12-26)

## 3551. proactive compaction algorithms cannot restore contiguous blocks as fast as they are consumed under pressure and restore slowly even when nearly all memory is free: compaction throughput is a fundamental rate limit — measurement — https://www.alexdelis.eu/Publications/MDR-Systor19.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The compaction rate ceiling documented: even well-designed compaction cannot keep up with fragmentation creation — the machinery fights a losing battle on rate not just latency. Explains why fragmentation is a steady-state property: destruction outpaces repair structurally. Prevention through allocation policy dominates cure through compaction.
