# Wave: entry 1694 (2026-12-24)

## 1694. zram compressed writeback lands in linux 7.0: uncompressed writeback path replaced, cpu power savings especially on laptops — phoronix merge report — https://www.phoronix.com/news/Linux-7.0-MM
- Grade: B (kernel merge report)
- Bucket: memory-management. The zram writeback inefficiency this ledger flagged is fixed upstream: compressed writeback replaces the sub-optimal uncompressed path. Distribution kernel age determines whether the fix is present — a zram tuning consideration that was correct-as-designed becomes obsolete by kernel upgrade.
