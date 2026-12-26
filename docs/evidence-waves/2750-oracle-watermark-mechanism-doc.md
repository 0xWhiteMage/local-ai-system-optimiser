# Wave: entry 2750 (2026-12-26)

## 2750. oracle vendor documentation of the watermark direct-reclaim mechanism: allocation requests forced into synchronous reclaim at the min watermark stall nondeterministically — increasing activation watermark delays or avoids stalling at the cost of excessive background activity — vendor documentation — https://blogs.oracle.com/linux/anticipating-your-memory-needs

- Grade: A (vendor documentation)
- Bucket: linux-memory. The tradeoff stated officially: watermark tuning moves the reclaim transition earlier at the cost of background activity when there is no real threat — so even this vendor-documented knob is a balance, not a free win. The nondeterministic latency of the direct path is the documented mechanism behind half the tail-latency findings in this ledger. Vendor-grade support for watermark headroom existing, with the boundary condition documented.
