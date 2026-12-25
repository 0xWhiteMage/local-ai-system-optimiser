# Wave: entry 2089 (2026-12-25)

## 2089. ingens proactive compaction cannot restore contiguous blocks as fast as they are consumed under pressure: restoration rate is the binding constraint — comparative measurement — https://www.alexdelis.eu/Publications/MDR-Systor19.pdf
- Grade: A- (controlled comparison)
- Bucket: memory-fragmentation. The compaction rate limit quantified: even proactive schemes lose the race when allocation pressure is high — restoration bandwidth is finite. For inference hosts allocating gb-scale hugepage regions at model load, compaction cannot keep up with demand in real time. Pre-allocation at boot (before fragmentation) remains the only reliable hugepage strategy — consistent with the project's memmap design.
