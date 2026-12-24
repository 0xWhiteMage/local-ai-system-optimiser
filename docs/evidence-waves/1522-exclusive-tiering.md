# Wave: entry 1522 (2026-12-24)

## 1522. exclusive tiering degrades under fast-memory pressure: keeping promoted-page copies in slow memory outperforms migration-only strategies — nomad analysis — https://arxiv.org/html/2401.13154v2
- Grade: A- (systematic evaluation)
- Bucket: memory-tiering. Migration-based tiering's hidden failure: exclusive placement (page in exactly one tier) degrades significantly when fast memory pressures — non-exclusive copies survive demotion storms. Memory-tiering design assumptions invert under pressure: the strategy that's optimal at steady state fails exactly when memory is scarce.
