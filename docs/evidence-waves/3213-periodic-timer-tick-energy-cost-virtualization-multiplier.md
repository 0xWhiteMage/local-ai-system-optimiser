# Wave: entry 3213 (2026-12-26)

## 3213. the periodic timer tick forces idle cpus out of sleep states constantly and multiplies across virtualized guests: 50 guests at 1000hz create 50000 effective ticks — kernel documentation — https://people.eecs.berkeley.edu/~culler/cs262b/sp09/papers/maximum_tickless2007.pdf

- Grade: A (kernel documentation)
- Bucket: linux-kernel. The tick-energy mechanism documented: polling-based timekeeping is structurally incompatible with idle power management — every wakeup costs re-entry energy. Dynticks exists precisely because the default was wrong. Explains residual power draw on idle inference hosts: kernel architecture choices set power floors. Virtualized inference multiplies the cost linearly with guests.
