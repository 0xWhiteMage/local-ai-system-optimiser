# Wave: entry 4184 (2026-12-26)

## 4184. more than 80 percent of user pageblocks are tainted by the presence of just a few kernel pages with 90 percent containing less than 10 percent kernel pages: unmovable kernel allocations spread fragmentation disproportionately — measurement — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The kernel pollution mechanism documented: a tiny number of unmovable kernel pages contaminates most user memory blocks making hugepage allocation fail not from memory pressure but from kernel placement — fragmentation is kernel-placement-caused. Kernel pages are poison. Tiny allocations huge damage.
