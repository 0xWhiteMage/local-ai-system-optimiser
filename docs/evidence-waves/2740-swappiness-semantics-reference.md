# Wave: entry 2740 (2026-12-26)

## 2740. swappiness is not a percentage and not a switch: it is the relative cost of swap io versus filesystem io, 100 is break-even, range 0-200 since kernel 5.8 — reference documentation — https://linuxize.com/post/how-to-change-the-swappiness-value-in-linux/

- Grade: C+ (accurate reference documentation)
- Bucket: linux-memory. The semantics reference: swappiness is a cost ratio not a throttle — values above 100 assert swap is cheaper than filesystem paging, which is arithmetic-true for compressed ram swap. The per-workload starting-point table (database 1-10, zram 100-180) documents practitioner convergence on workload-dependent tuning — even the introductory literature no longer pretends a universal value exists.
