# Wave: entry 2809 (2026-12-26)

## 2809. direct reclaim latency is charged to whichever application allocates at the wrong moment: scan cost plus writeback in the allocating context — pgscan versus pgsteal ratio distinguishes cheap file reclaim from expensive anon writeback — diagnostics documentation — https://virtualserversvps.com/blog/vm-watermark-min-free-kbytes-direct-reclaim-vps/

- Grade: B+ (diagnostics documentation)
- Bucket: linux-memory. The tail-latency mechanism in operational detail: direct-reclaim cost lands on innocent bystanders — any allocation can pay for the system's memory shortage, which is why tails degrade without obvious cause. The scan-to-steal ratio diagnostic distinguishes reclaim scanning cheap clean file pages from forcing expensive anonymous writeback — different fixes for different ratios. Watermark validation methodology included: measure allocstall before and after, revert if tails do not improve.
