# Wave: entry 1691 (2026-12-24)

## 1691. the hostage crisis: sparse surviving allocations pin superblocks preventing driver reclamation, causing oom failures even when user-visible allocations are minimal — cuda allocator characterization — https://doi.org/10.1109/ipdpsw71298.2026.00026
- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-memory. GPU memory fragmentation has a ratchet mechanism: one surviving allocation per superblock pins the entire block — small residual allocations hold large physical memory hostage. Explains the fragmentation-is-irreversible-ratchet findings at the driver level: freeing most memory does not free memory. Allocation lifetime distribution determines memory efficiency, not just peak usage.
