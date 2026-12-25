# Wave: entry 2028 (2026-12-25)

## 2028. vm.max_map_count vendor-required at 262144 minimum for mmap-heavy applications: application upgrades increased usage 60 percent overnight causing production heap failures — elastic documentation and incident — https://www.elastic.co/docs/deploy-manage/deploy/self-managed/vm-max-map-count
- Grade: A- (vendor documentation plus production incident)
- Bucket: memory-config. The mmap-count limit as a production failure mode: default 65530 is fine until an application update silently raises usage — then allocation failures with no obvious cause. Inference relevance: engines mmap model files but use few mappings per file, so the risk is low for pure inference — but hosts running vector databases or retrieval infrastructure alongside inference hit this. Vendor-documented bounded sysctl, but the value is application-dependent — detection of proximity-to-limit is the read-only actionable.
