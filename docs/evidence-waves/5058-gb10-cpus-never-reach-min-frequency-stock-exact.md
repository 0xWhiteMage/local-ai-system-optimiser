# Wave: entry 5058 (2026-12-26)

## 5058. stock gb10 cpus basically never reach minimum frequency because cppc energy_perf defaults to 0 maximum performance making idle power unnecessarily high — measurement — https://forums.developer.nvidia.com/t/suggestions-for-reducing-idle-power-consumption/348562

- Grade: B+ (user measurement on target hardware)
- Bucket: gb10. The cppc default cost: energy_perf zero pins frequency high making idle power wasteful by default — cppcepp target evidence hardened. direct platform replication.
