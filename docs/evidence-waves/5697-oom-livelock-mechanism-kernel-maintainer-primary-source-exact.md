# Wave: entry 5697 (2026-12-26)

## 5697. the oom livelock mechanism documented by the kernel memory maintainer — with fast ssds page reclaim always nominally succeeds because some cache pages finish reading during lru scans so the oom killer never engages even as userspace stops making progress indefinitely making psi stall time the only correct memory pressure signal — kernel maintainer primary source — https://lkml.iu.edu/hypermail/linux/kernel/1908.0/07071.html

- Grade: A (kernel maintainer primary source)
- Bucket: memory-evidence. The livelock mechanism primary source: nominal reclaim success hides userspace deadlock making event counters structurally misleading and stall time fundamental — maintainer documented.
