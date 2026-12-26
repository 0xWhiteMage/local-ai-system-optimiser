# Wave: entry 4976 (2026-12-26)

## 4976. the schedutil governor computes frequency as 1.25 times the utilization-proportional value baking in a fixed 25 percent headroom making its behavior a hardcoded heuristic not adaptive — kernel documentation — https://docs.kernel.org/7.0/admin-guide/pm/cpufreq.html

- Grade: A (kernel documentation)
- Bucket: linux-power. The schedutil magic constant: frequency selection uses a fixed 1.25x utilization multiplier making the governor response curve arbitrary and unchangeable — hardcoded. heuristic. not principled.
