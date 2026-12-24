# Wave: entry 1735 (2026-12-24)

## 1735. synchronous page promotion beats asynchronous on tiered memory, contradicting the prevailing literature assumption: wrong choice degrades throughput up to 15 percent — measured trade-off study — https://www.dpss.inesc-id.pt/~ler/projects/glog/pubs/inforum2026-artigo-carvalho.pdf
- Grade: A- (controlled measurement)
- Bucket: memory-tiering. Another universal-assumption reversal: async promotion is assumed safer but synchronous wins on both throughput and tail latency (selected-to-promoted latency up to 26x lower). The gap between memory tiers determines the correct policy — machine-dependent, no universal answer. Even kernel memory-tiering research inverts under measurement.
