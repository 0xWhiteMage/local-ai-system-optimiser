# Wave: entry 2831 (2026-12-26)

## 2831. zswap versus zram measured under identical memory pressure: python workload touching every page in random order inside a 1gb cgroup — theory-only comparisons displaced by measurement — https://www.bigiron.cc/guides/zswap-vs-zram-measured-under-memory-pressure

- Grade: B+ (controlled measurement)
- Bucket: zram-zswap. The comparison the theory literature never ran: identical pressure workload against both mechanisms in a bounded cgroup. Compression-swap comparisons in the abstract are meaningless because behavior depends on access pattern, compressibility, and backing — the measurement harness is the contribution. Replicated the cgroup-accounting finding that these mechanisms behave differently under identical nominal pressure.
