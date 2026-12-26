# Wave: entry 4527 (2026-12-26)

## 4527. hugepage fault latency is 105x base-page latency when unfragmented but only 2.1x when fragmented because 98 percent of allocations fall back to base pages making fragmentation paradoxically reduce fault cost — measurement — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf

- Grade: A- (peer-reviewed measurement, OSDI)
- Bucket: linux-memory. The fragmentation paradox documented: fragmented systems have lower fault latency because hugepages cannot form making the tax self-limiting but unpredictable — fragmentation hides cost. 98 percent fallback. Self-limiting.
