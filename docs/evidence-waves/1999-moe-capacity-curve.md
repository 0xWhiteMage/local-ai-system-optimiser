# Wave: entry 1999 (2026-12-25)

## 1999. moe expert-cache capacity response measured smooth and monotonic: iteration time 0.99s at 448gb cache degrading to 2.76 at 64gb — no cliff, no plateau — capacity sweep — https://arxiv.org/html/2608.12103v1
- Grade: A- (controlled capacity sweep with variance reporting)
- Bucket: kv-cache. A rare smooth-curve measurement in a ledger full of cliffs: expert-cache value degrades smoothly with capacity — contrasting sharply with the kv-cache lru cliff at 1.197x capacity. The difference is mechanism: expert caching has partial hit value at every capacity, while prefix caching is all-or-nothing per request. Capacity planning for moe offload can interpolate; prefix-cache capacity cannot.
