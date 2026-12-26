# Wave: entry 4414 (2026-12-26)

## 4414. minor page fault cost mode lies between 1024 and 4096 cpu cycles including lazy allocation with penalty consisting of fault handler plus copy-on-write — measurement — https://arxiv.org/abs/1811.01412

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The fault cycle cost quantified: every minor fault burns thousands of cycles making memory allocation a direct cpu tax proportional to page count — faults cost thousands of cycles. Per-page tax exact. Lazy allocation trades.
