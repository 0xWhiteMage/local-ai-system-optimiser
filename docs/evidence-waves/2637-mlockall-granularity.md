# Wave: entry 2637 (2026-12-25)

## 2637. mlockall convenience versus locking cost tradeoff: locking entire address space ties up memory used only by non critical threads — documentation guidance — https://man7.org/linux/man-pages/man2/mlock.2.html
- Grade: B+ (documentation)
- Bucket: memory-management. Even within the locking decision there is a granularity tradeoff: blanket locking wastes memory on non critical regions, selective locking requires application knowledge. Another instance of configuration requiring workload knowledge — no universal answer at the syscall level.
