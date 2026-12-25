# Wave: entry 2178 (2026-12-25)

## 2178. misaligned huge pages in cloud vms waste the benefit entirely: detecting and fixing alignment improves 20.45 percent average, up to 97 percent — measurement — https://doi.org/10.1145/3828161.3857854
- Grade: A- (peer-reviewed measurement)
- Bucket: memory-management. The hugepage benefit is conditional on alignment the vm may not provide: virtualized hugepages can be backed by fragmented host memory — the tlb benefit exists on paper while the physical contiguity doesn't. Cloud inference hosts may pay hugepage costs without hugepage benefits. Hardware-virtualization interaction that measurement must verify rather than assume.
