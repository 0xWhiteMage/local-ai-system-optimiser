# Wave: entry 1803 (2026-12-25)

## 1803. inference optimizations are not portable: kv pruning +1.75x on apple silicon but negative on desktop nvidia; all speculative decoding methods reduce throughput on apple despite 2-6x server gains — optimization portability study — https://borowiecki.dev/pdf/2610.31479
- Grade: A- (systematic cross-platform evaluation)
- Bucket: measurement-methodology. The portability negative-result formalized across four optimization families: a speedup is a joint function of technique, runtime, hardware contract, and workload regime — not a property of the technique. Public metal lacks async copy so cuda kernel designs transfer only partially. The strongest evidence yet for the project's platform-specific rather than universal advice structure.
