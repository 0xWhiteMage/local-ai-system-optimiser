# Wave: entry 1429 (2026-12-24)

## 1429. watermark boosting causes runaway reclaim: fragmentation events trigger escalating reclaim that doesn't terminate — kernel regression analysis — https://lore-kernel.gnuweeb.org/lkml/20200226080426.GA3818@techsingularity.net/
- Grade: A- (upstream kernel analysis by mm maintainer)
- Bucket: memory-reclaim. Even kernel memory-heuristics can run away: watermark boosting — introduced to counter fragmentation — caused escalating reclaim loops that didn't terminate, requiring upstream fixes. Memory-management heuristics interact in ways their individual designs don't predict: the reclaim system is a feedback controller that can oscillate.
