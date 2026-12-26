# Wave: entry 3485 (2026-12-26)

## 3485. more than 80 percent of user page blocks are tainted by unmovable kernel allocations preventing compaction from ever forming free hugepages: kernel memory placement dooms the compaction machinery — measurement — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The compaction-failure root mechanism nailed: kernel fallback allocations scatter unmovable pages through user blocks and compaction cannot move them — fragmentation is a one-way ratchet once tainted. The irreparable-fragmentation finding explained at mechanism level. Only allocation-time prevention works; cure is impossible.
