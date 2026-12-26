# Wave: entry 2817 (2026-12-26)

## 2817. cgroup oom victim selection uses the cgroup memory.max as totalpages not system ram: oom_score_adj impact scales with cgroup size, relative ordering can change, and the triggering process is not automatically the victim — kernel internals documentation — https://kernel-internals.org/mm/memcg-oom/

- Grade: A- (kernel internals documentation)
- Bucket: linux-memory. The oom-killer arithmetic exposed: the same process is more or less attractive as a victim depending on which container boundary the oom occurs in — victim selection is container-relative, not system-absolute. Capacity planning must account for the fact that small cgroups mute oom_score_adj protection: a process protected at system level may be first victim inside its container.
