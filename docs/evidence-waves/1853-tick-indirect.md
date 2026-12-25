# Wave: entry 1853 (2026-12-25)

## 1853. timer interrupt overhead measured at 0.5-1.5 percent at 1000hz linearly proportional to tick rate — but indirect cache/pipeline effects account for up to 85 percent of the total and grow with processor speed — context-switch measurement — https://www.usenix.org/legacy/events/expcs07/papers/4-tsafrir.pdf
- Grade: A- (controlled measurement, foundational)
- Bucket: measurement-methodology. The timer tick cost decomposition: direct overhead is small and shrinking but indirect effects dominate — interrupts evict cache state that must be rebuilt. Explains why tick overhead is unmeasurable-in-general: it depends on what the interrupted workload had in cache. For inference: a decode loop interrupted mid-kernel-wait pays the refetch cost invisibly. Nohz/isolation levers trade against the kernel's housekeeping needs — bounded upside, workload-dependent.
