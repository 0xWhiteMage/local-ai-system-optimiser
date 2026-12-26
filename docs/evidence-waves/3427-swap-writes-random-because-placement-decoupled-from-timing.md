# Wave: entry 3427 (2026-12-26)

## 3427. the linux vm system decides where to swap independently of when to swap producing random writes that flash handles poorly: swap io structure is anti-flash by design — analysis — https://www.usenix.org/legacyurl/flashvm-revisiting-virtual-memory-hierarchy

- Grade: A- (peer-reviewed analysis)
- Bucket: linux-memory. The swap-write structure documented: placement-timing decoupling forces random write patterns even though flash strongly prefers sequential — the vm subsystem was designed for rotational disks. Write amplification is architectural not tunable. Swap on flash inherits a mismatch no sysctl can fix.
