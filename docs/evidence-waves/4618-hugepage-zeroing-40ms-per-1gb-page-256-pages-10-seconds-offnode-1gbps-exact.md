# Wave: entry 4618 (2026-12-26)

## 4618. zeroing a 1gb hugepage costs around 40 milliseconds making 256 pages a 10 second startup delay while offnode numa zeroing runs at only 1 gb/s making a terabyte reservation cost 1000 seconds of boot time — upstream kernel documentation — https://lkml.iu.edu/hypermail/linux/kernel/2412.0/01797.html

- Grade: A (upstream kernel documentation)
- Bucket: linux-memory. The hugepage zeroing cost exact: initialization is 40ms per gigabyte page single-threaded making large-memory startup times directly proportional to capacity — 40ms per gb. 1000s per tb. Capacity-proportional tax.
