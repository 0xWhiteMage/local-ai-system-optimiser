# Wave: entry 2324 (2026-12-25)

## 2324. grpc beats http for edge inference transport but costs increased cpu utilization at the edge — tradeoff measured — https://doi.org/10.1109/bigdata59044.2023.10386142
- Grade: B+ (controlled measurement)
- Bucket: serving-config. Even transport-protocol optimization has a cost shape: efficiency gains in transfer paid in cpu. On bandwidth-constrained edges the trade favors grpc; on cpu-constrained it may not. Every optimization is a resource exchange — measurement must cover both sides of the exchange.
