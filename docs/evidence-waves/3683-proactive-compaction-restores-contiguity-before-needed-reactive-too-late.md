# Wave: entry 3683 (2026-12-26)

## 3683. reactive compaction cannot restore contiguous blocks as fast as allocation needs them: proactive background compaction maintains availability but must identify cold blocks correctly or wastes cpu — measurement — https://www.alexdelis.eu/Publications/MDR-Systor19.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The compaction timing problem documented: by the time allocation triggers compaction the fragmentation has already caused the stall — the work must happen before the need. Ingens proactive compaction fails to keep pace demonstrating timing alone is insufficient without correct block selection. Compaction is necessary but insufficient.
