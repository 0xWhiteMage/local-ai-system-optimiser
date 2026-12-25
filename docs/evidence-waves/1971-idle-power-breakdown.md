# Wave: entry 1971 (2026-12-25)

## 1971. idle servers consume 60-66 percent of peak power with cpu only a quarter of system power: memory and cooling dominate the baseline — idle power modeling measurement — https://www.fim.uni-passau.de/fileadmin/dokumente/fakultaeten/fim/lehrstuhl/meer/publications/pdf/Basmadjian2012c.pdf
- Grade: A- (systematic measurement)
- Bucket: energy. Why cpu-centric power tuning misses most of the idle bill: memory and fans are larger fractions than the processor. For inference hosts idle between serving bursts: the biggest idle savings are memory-system and platform-level, not cpufreq. Utilization below 30% is typical — the idle state dominates lifetime energy. Validates the project's attention to memory-clock and platform power rather than only cpu frequency.
