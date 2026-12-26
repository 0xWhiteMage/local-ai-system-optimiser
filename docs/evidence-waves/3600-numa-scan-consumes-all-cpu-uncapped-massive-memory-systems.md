# Wave: entry 3600 (2026-12-26)

## 3600. on overloaded large-memory systems numa balancing pte scanning can consume essentially all cpu time leaving tasks unable to progress: the kernel must cap scanning at 3 percent of runtime — kernel patch — https://lkml.iu.edu/hypermail/linux/kernel/1511.0/03658.html

- Grade: A (upstream kernel maintainer documentation)
- Bucket: numa. The scan-cost catastrophe documented by the maintainer: scanning cost scales with task count times memory size — on a 12tb machine with 2000 tasks the machinery eats the machine it is meant to optimize. Even a corrective mechanism has a correctness bound. Automatic numa balancing has a workload-size domain where it is pure harm.
