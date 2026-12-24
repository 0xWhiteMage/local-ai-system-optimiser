# Wave: entry 1533 (2026-12-24)

## 1533. vfs_cache_pressure zero never reclaims dentries and inodes: the extreme retention setting can itself cause out-of-memory conditions — kernel-official documentation — https://docs.kernel.org/admin-guide/sysctl/vm.html
- Grade: A (kernel-official documentation)
- Bucket: kernel-tunables. The metadata-retention trap: vfs_cache_pressure=0 makes the kernel NEVER reclaim dentry/inode caches under memory pressure — leading to OOM while memory sits in unfreeable metadata caches. Kernel cache tunables have pathological endpoints in both directions: aggressive reclaim costs performance, zero reclaim costs correctness.
