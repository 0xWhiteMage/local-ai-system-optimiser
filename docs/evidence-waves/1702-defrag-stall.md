# Wave: entry 1702 (2026-12-24)

## 1702. thp defrag=madvise causes synchronous compaction stalls in production database engines: tpc-ds query 14 percent slower, 177593 compaction stalls versus zero with defer — apache impala production analysis — https://issues.apache.org/jira/browse/IMPALA-15838
- Grade: B+ (production workload measurement with mechanism)
- Bucket: memory-management. The THP cost mechanism is now precisely attributed: even madvise mode compacts synchronously at fault time when memory is fragmented, stalling hash-table builds mid-query. The defrag knob is a second, independent axis of the THP problem — defer eliminates the stalls entirely. Fragmented page cache turns madvise into a latency trap; the common advice to enable madvise is incomplete without defrag analysis.
