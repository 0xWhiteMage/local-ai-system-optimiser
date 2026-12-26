# Wave: entry 3282 (2026-12-26)

## 3282. goodput across six serving systems spans 15.7x while per-token latency varies only 2.5x: batching policy and kv efficiency not kernel speed determine serving capacity — measurement — https://www.ijisae.org/index.php/IJISAE/article/download/8406/7391/14037

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The scheduler-dominance result quantified: memory management and batching determine capacity an order of magnitude more than execution speed. Paged kv halves memory footprint 71 to 38gb for the same model. Serving system selection is the largest controllable variable — more replication that engine and scheduler choice dominate hardware-level tuning.
