# Wave: entry 3655 (2026-12-26)

## 3655. anonymous swap readahead achieves only 55 percent hit ratio wasting 45 percent of read traffic compared to file readahead at 93 percent: anonymous memory access is poorly predicted by sequential heuristics — measurement — https://lpc.events/event/20/contributions/2421/attachments/2116/4689/Better%20Anon%20(Swap)%20Readahead%20(2).pdf

- Grade: B+ (kernel conference measurement)
- Bucket: linux-memory. The readahead mismatch quantified: sequential heuristics designed for files fail for anonymous memory whose access patterns are allocation-shaped not extent-shaped — nearly half of swap read traffic is wasted. Readahead effectiveness is workload-access-pattern-shaped. For compressed memory swap readahead actively undoes reclaim.
