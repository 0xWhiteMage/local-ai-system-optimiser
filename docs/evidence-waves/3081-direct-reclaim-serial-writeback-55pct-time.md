# Wave: entry 3081 (2026-12-26)

## 3081. direct reclaim spends 54.8 percent of its time in serial page writeback after shrinking: the allocating thread waits for io it did not cause — kernel mechanism measurement — https://www.usenix.org/system/files/atc25-li-wentong.pdf

- Grade: A (peer-reviewed kernel measurement)
- Bucket: linux-memory. The direct-reclaim latency mechanism quantified: the synchronous reclaim path serializes shrinking and writeback, so allocation latency inherits dirty-page io latency directly. Mechanism evidence for why watermark headroom matters: keeping reclaim out of the allocating threads path entirely is the only complete fix. Parallelizing reclaim helps but the structural answer is never entering direct reclaim.
