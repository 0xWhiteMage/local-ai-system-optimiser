# Wave: entry 3792 (2026-12-26)

## 3792. 31 percent of all evicted pages are re-faulted back meaning eviction quality is poor: each re-fault costs 100x or more increased read latency — measurement — https://rausavar.github.io/pubs/liang_atc20.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The eviction-quality measurement documented: nearly a third of eviction decisions are wrong in practice so reclaim traffic is substantially self-inflicted — the system pays eviction cost then immediately pays reload cost. Memory management effectiveness is bounded by prediction quality not mechanism speed. Reclaim volume is not reclaim progress.
