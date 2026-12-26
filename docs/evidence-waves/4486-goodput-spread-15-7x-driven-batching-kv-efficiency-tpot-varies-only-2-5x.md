# Wave: entry 4486 (2026-12-26)

## 4486. serving goodput varies 15.7x across systems driven almost entirely by batching policy and kv-cache efficiency while per-token latency varies only 2.5x making scheduling the dominant optimization — measurement — https://www.ijisae.org/index.php/IJISAE/article/download/8406/7391/14037

- Grade: A- (systematic benchmark)
- Bucket: serving. The scheduling dominance documented: goodput spread is 6x wider than latency spread making batching and memory management the primary serving optimization — scheduling dominates. 15.7x versus 2.5x. Memory management wins.
