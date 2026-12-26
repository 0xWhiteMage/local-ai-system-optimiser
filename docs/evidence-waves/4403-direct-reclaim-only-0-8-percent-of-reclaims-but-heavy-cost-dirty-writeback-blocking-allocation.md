# Wave: entry 4403 (2026-12-26)

## 4403. direct reclaims are only 0.8 percent of all reclaims under common use cases but carry heavy cost because dirty pages must be written back synchronously blocking allocation — measurement — https://rausavar.github.io/pubs/liang_atc20.pdf

- Grade: A- (peer-reviewed measurement, ATC)
- Bucket: linux-memory. The direct reclaim rarity documented: rare but expensive synchronous reclaim events cause disproportionate latency making tail latency reclaim-driven — direct reclaim is rare. Cost is heavy. Tail is reclaim.
