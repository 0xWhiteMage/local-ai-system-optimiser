# Wave: entry 3023 (2026-12-26)

## 3023. improved zswap shrinker protection reduces swapins 64 percent and kernel build time 10.3 percent: protection decay coupled with stores was erasing warm-page protection — upstream fix documentation — https://lkml.indiana.edu/hypermail/linux/kernel/2408.0/04839.html

- Grade: A- (upstream fix documentation)
- Bucket: linux-memory. The protection-scheme bug quantified: the original shrinker defense against hot-page writeback decayed with store activity so bursts of cold writes erased protection for everything warm — mechanism-level coupling failure. Validates the zswap-evolving evidence: these mechanisms are under active repair, making any static configuration guidance version-dependent.
