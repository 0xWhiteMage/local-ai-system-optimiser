# Wave: entry 4472 (2026-12-26)

## 4472. one-gigabyte page allocations fail 71-94 percent of the time due to lack of contiguous physical memory even during promotion making giant pages unusable in practice — measurement — https://arxiv.org/abs/2011.12092

- Grade: A- (peer-reviewed measurement, ASPLOS)
- Bucket: linux-memory. The giant page failure documented: 1gb allocations fail nearly always making 2mb the only practical large page size — giant pages fail 71-94 percent. Contiguity impossible. 2mb is ceiling.
