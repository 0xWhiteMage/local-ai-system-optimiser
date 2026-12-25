# Wave: entry 2579 (2026-12-25)

## 2579. page refault rates reveal thrashing: 31 percent of evicted pages are refaulted under common use — eviction is buying nothing — measurement — https://rausavar.github.io/pubs/liang_atc20.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: memory-management. The refault metric as a memory-pressure diagnostic: when a third of evictions are immediately needed again, reclaim is pure overhead — memory is being churned not saved. Supports using refault rates rather than free memory as the memory-health signal in monitoring.
