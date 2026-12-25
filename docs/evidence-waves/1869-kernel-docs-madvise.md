# Wave: entry 1869 (2026-12-25)

## 1869. kernel documentation itself recommends madvise-only for embedded and memory-constrained systems: system-wide hugepages can allocate 2m for a 1-byte touch — vendor documentation — https://docs.kernel.org/admin-guide/mm/transhuge.html
- Grade: A+ (kernel documentation)
- Bucket: memory-management. The kernel's own documentation endorses the project's architecture exactly: madvise for applications that benefit without risking memory waste, never-system-wide where memory is precious. Also documented: never in sysfs does not fully disable because madvise MADV_COLLAPSE bypasses the settings — a detection caveat for the doctor's thp reporting.
