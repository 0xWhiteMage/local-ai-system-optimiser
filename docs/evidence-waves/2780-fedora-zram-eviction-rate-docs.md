# Wave: entry 2780 (2026-12-26)

## 2780. fedora zram documentation: compression halves eviction effectiveness to 50 percent versus 100 percent for drive swap, but runs an order of magnitude faster — 0.1 percent overhead when untouched — vendor documentation — https://fedoraproject.org/wiki/Changes/SwapOnZRAM

- Grade: A- (distro vendor documentation)
- Bucket: zram-zswap. The zram trade in vendor-documented numbers: compressed swap evicts at half the rate of disk swap because the pages stay in ram — but moves an order of magnitude faster. Eviction effectiveness and eviction speed are different axes; zram wins speed at the cost of capacity relief. Capacity-constrained hosts need disk swap or more ram; latency-constrained hosts want zram.
