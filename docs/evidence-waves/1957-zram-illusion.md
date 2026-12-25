# Wave: entry 1957 (2026-12-25)

## 1957. zram eviction is only half effective because compressed pages stay in ram: fedora incident — oom killer never fired because swap prevented allocation failure while the machine thrashed into a hard poweroff — documented incident with distro-config comparison — https://github.com/LorbusChris/bluespin/blob/main/docs/memory-pressure.md
- Grade: A- (documented production incident)
- Bucket: memory-management. The zram safety illusion documented end-to-end: swap-on-zram evicts at ~50% net rate because compression pins pages in the same memory it frees — so under genuine pressure the machine enters a failure regime where the oom killer cannot fire (allocations technically succeed) but nothing works. Memory-overcommit mechanisms convert clean deaths into prolonged thrashing. For inference hosts: zram is not a safety net for gpu-class allocations — they cannot be swapped at all — it only delays the reckoning for cpu memory.
