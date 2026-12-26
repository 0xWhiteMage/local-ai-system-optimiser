# Wave: entry 4441 (2026-12-26)

## 4441. numa balancing pte scanning had to be capped at 3 percent of runtime after unbounded scanning consumed essentially all cpu time on overloaded large-memory systems — kernel commit — https://lkml.iu.edu/hypermail/linux/kernel/1511.0/03658.html

- Grade: A (kernel maintainer documentation)
- Bucket: linux-memory. The scan overhead documented: numa balancing scanning can consume the entire machine requiring kernel-level caps making observability machinery itself resource-limited — scanning is expensive. Kernel caps at 3 percent. Observability costs.
