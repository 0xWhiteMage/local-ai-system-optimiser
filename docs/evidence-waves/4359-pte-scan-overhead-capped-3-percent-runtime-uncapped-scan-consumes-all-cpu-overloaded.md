# Wave: entry 4359 (2026-12-26)

## 4359. uncapped autonuma pte scanning consumes essentially all cpu time on overloaded large-memory systems forcing the kernel to cap scan overhead at 3 percent of runtime: corrective machinery needs its own bounds — measurement — https://lkml.iu.edu/hypermail/linux/kernel/1511.0/03658.html

- Grade: A- (kernel maintainer measurement)
- Bucket: numa. The scan cost documented: numa balancing can consume the entire machine making the fix itself require resource limits — scanning is unbounded. Correction needs correction. autonuma cost confirmed.
