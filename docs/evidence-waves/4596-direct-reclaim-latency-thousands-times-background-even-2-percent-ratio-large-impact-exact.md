# Wave: entry 4596 (2026-12-26)

## 4596. direct reclaim latency can be thousands of times the latency of background reclaim with even a 2 percent direct reclaim ratio inducing large application latency because allocations wait for reclaim to finish — measurement — https://rausavar.github.io/pubs/liang_atc20.pdf

- Grade: A- (peer-reviewed measurement, USENIX ATC)
- Bucket: linux-memory. The direct-reclaim cliff quantified: synchronous reclaim is orders of magnitude costlier than kswapd making memory headroom the difference between background and foreground reclaim — direct reclaim 1000x costlier. 2 percent hurts. Headroom prevents.
