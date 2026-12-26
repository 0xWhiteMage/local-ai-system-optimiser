# Wave: entry 5504 (2026-12-26)

## 5504. gb10 device memory allocations are not charged to process memory cgroups making memorymax ineffective and container memory limits unable to prevent the freeze — reproducible bug report — https://forums.developer.nvidia.com/t/poor-memory-handling-on-gb10-with-unified-memory/390055

- Grade: B+ (reproducible bug report)
- Bucket: gb10. cgroup-evidence. The gb10 accounting hole replicated: cgroup memory limits cannot bound gpu allocations making container isolation broken on unified memory nvidia — reproduced. cross vendor replication of the amd gtt finding.
