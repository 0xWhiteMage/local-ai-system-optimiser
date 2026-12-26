# Wave: entry 2708 (2026-12-26)

## 2708. nvidia-smi queries themselves initialize gpus when persistence is off: the initialization causes the high power reading being observed — idle power measurement artifact — vendor forum resolution — https://superuser.com/questions/1652449/why-does-my-gpus-keeping-a-high-power-usage-even-without-any-workload

- Grade: C+ (documented operator resolution, vendor-adjacent)
- Bucket: nvidia-pcie. The observer effect quantified: with persistence off, each nvidia-smi query reinitializes the GPU — so the operator measuring idle power causes the power draw they measure. Persistence mode eliminates both the initialization cost and the measurement artifact simultaneously. Fifth corroboration of the persistence-mode recommendation with the mechanism spelled out: the measurement itself was the load.
