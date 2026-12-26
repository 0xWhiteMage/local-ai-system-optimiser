# Wave: entry 4754 (2026-12-26)

## 4754. the oom victim can take unbounded time to exit when blocked in uninterruptible sleep waiting on locks held by tasks looping in the allocator requiring the oom reaper kernel thread as a workaround — upstream documentation — https://github.com/torvalds/linux/commit/aac453635549699c13a84ea1456d5b0e574ef855

- Grade: A+ (upstream kernel commit documentation)
- Bucket: linux-memory. The kill-not-instant structural flaw: sigkill does not guarantee memory release because victim exit requires resources the system lacks making oom recovery fundamentally racy — unbounded exit. reaper workaround. structural.
