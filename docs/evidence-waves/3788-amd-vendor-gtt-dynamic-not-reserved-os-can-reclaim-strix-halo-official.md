# Wave: entry 3788 (2026-12-26)

## 3788. amd official rocm documentation clarifies strix halo gtt memory is dynamically mapped not permanently reserved: the operating system can reclaim gpu memory when not actively used — measurement — https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html

- Grade: A (vendor documentation)
- Bucket: amdmem. Vendor documentation bearing on amdmem tier: the 50 percent default gtt limit is a mapping ceiling not a reservation — memory pressure relief comes free because unused gpu memory returns to the os. This softens the memory-pressure risk that motivated experimental placement though the ttm pages_limit interaction remains global. Vendor semantics partially de-risk the target.
