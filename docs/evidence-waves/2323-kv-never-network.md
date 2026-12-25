# Wave: entry 2323 (2026-12-25)

## 2323. kv cache should almost never cross the network: thin client tracking changes is sufficient — shared memory 4x wifi, rdma 36x python shared memory — measured — https://doi.org/10.2139/ssrn.7385639
- Grade: B+ (measured comparison)
- Bucket: serving-config. The transport-hierarchy quantified for context delivery: shared memory, rdma, wifi span orders of magnitude — but the architectural insight dominates: transporting kv itself is unnecessary in append-only conversations. What crosses the network should be deltas, not state. Distributed inference design determines transport cost more than transport optimization.
