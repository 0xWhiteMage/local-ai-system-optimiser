# Wave: entry 2036 (2026-12-25)

## 2036. vfs_cache_pressure makes dentry fragmentation worse not better: free/used ratio degrades to 10-15:1 with aggressive reclaim — kernel list measurement — https://lkml.indiana.edu/0509.1/2435.html
- Grade: B+ (kernel developer measurement)
- Bucket: kernel-config. Counter-evidence against a popular tuning knob: preferential dentry reclaim fragments the slab worse because dentries pin small objects across pages — the cure amplifies the disease. The fragmentation is structural (62+ dentry objects per page), not reclaim-policy-fixable. Another popular sysctl that measurement rejects — consistent with the project's read-only posture on vm tunables.
