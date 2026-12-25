# Wave: entry 2221 (2026-12-25)

## 2221. swappiness as io-cost ratio demonstrated in kernel development: swappiness 115 chosen to ballpark ssd-swap versus spinning-disk-filesystem relative cost — postgres improvement measured — kernel-commit evidence — https://lwn.net/Articles/690069/
- Grade: A (kernel-commit evidence with benchmark)
- Bucket: memory-management. The swappiness-semantics evidence at the source: the kernel commit introducing refault balancing demonstrates the correct mental model — swappiness expresses the relative io cost of swap versus filesystem reload. Values above 100 are correct when swap is faster than the filesystem (zram always is). The kernel's own documentation of intent refutes the low-swappiness universal definitively.
