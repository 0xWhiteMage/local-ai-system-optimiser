# Wave: entry 4024 (2026-12-26)

## 4024. mmap-based inference bottleneck is dram capacity for holding model pages not io interface: page eviction causes repeated major faults making memory residency the performance determinant — measurement — https://doi.org/10.1109/icaiic68212.2026.11454159

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The mmap inference dependency quantified: memory-mapped model loading converts io performance into page-cache capacity dependence meaning available memory determines sustained inference speed — free memory is decode performance for mmap loading. Memory capacity is io performance. Page cache sizing is inference sizing.
