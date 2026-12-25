# Wave: entry 2452 (2026-12-25)

## 2452. batched io submission improves database throughput 14 percent by amortizing syscall overhead: batching trades queuing delay — adaptive sizing required — vldb measurement — https://www.vldb.org/pvldb/vol19/p2317-jasny.pdf
- Grade: A (vldb peer-reviewed)
- Bucket: io-storage. The batching tradeoff quantified: submission amortization versus queuing delay — adaptive batch sizing required because fixed batches are wrong at both extremes. The batching benefit is real but configuration-dependent: another instance of the tuning-is-workload-shaped pattern in storage. Inference model loading's io path inherits the same structure.
