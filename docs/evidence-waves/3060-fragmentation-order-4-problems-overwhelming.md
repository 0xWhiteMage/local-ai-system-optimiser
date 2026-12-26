# Wave: entry 3060 (2026-12-26)

## 3060. operator experience places the fragmentation danger threshold at buddy order 4: when free memory drops to order-4 blocks problems become overwhelmingly likely, and infiniband drivers need order-5-6 — operational documentation — https://savvinov.com/2019/10/14/memory-fragmentation-the-silent-performance-killer/

- Grade: C+ (experienced operator documentation)
- Bucket: linux-memory. The fragmentation severity scale operationalised: buddyinfo orders give a direct readable measure — free memory quantity means nothing without order distribution. Explains the silent-killer dynamic: systems can show ample free memory while being unable to allocate anything large. Direct validation of the compaction-stall detection design shipped in pr 2309: fragmentation symptoms are diverse precisely because fragmentation is invisible in standard memory metrics.
