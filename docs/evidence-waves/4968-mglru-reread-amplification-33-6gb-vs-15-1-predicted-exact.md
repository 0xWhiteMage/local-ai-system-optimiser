# Wave: entry 4968 (2026-12-26)

## 4968. measured storage traffic reaches 33.6gb per iteration where lru-predicted miss demand is only 15.1gb because mglru evicts and rereads pages making reclaim policy an io amplification factor — measurement — https://www.alphaxiv.org/abs/2608.12103

- Grade: A- (controlled measurement, GH200)
- Bucket: linux-memory. The mglru io amplification: eviction-reread cycles double storage traffic beyond logical misses making reclaim behavior an io performance variable — amplification measured. reread tax.
