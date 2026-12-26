# Wave: entry 4953 (2026-12-26)

## 4953. anonymous swap readahead achieves only 55 percent hit ratio wasting 45 percent of read traffic versus file readahead at 93 percent making swap readahead heuristics broken — kernel measurement — https://lpc.events/event/20/contributions/2421/attachments/2116/4689/Better%20Anon%20(Swap)%20Readahead%20(2).pdf

- Grade: A- (kernel conference measurement, LPC)
- Bucket: linux-memory. The swap readahead waste: nearly half of swap readahead is wasted because anon access patterns differ from files making swap io amplification structural — 45% waste. heuristic broken upstream.
