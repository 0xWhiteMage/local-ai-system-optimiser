# Wave: entry 1915 (2026-12-25)

## 1915. kernel 5.10 to 7.4: 24 percent geomean improvement at 83 percent of the power — and the amd-pstate-epp default transition in 6.12 caused a measurable mariadb regression — phoronix longitudinal benchmark — https://www.phoronix.com/review/linux-510-linux-74/2
- Grade: B+ (large benchmark matrix, single-system)
- Bucket: kernel-version. The kernel is a first-order performance variable measured longitudinally: six years of kernel development is worth 24% throughput at lower power — bigger than nearly any single tuning knob. But the regression inside the trend matters more: the distro-default governor transition (schedutil to amd-pstate-epp powersave) measurably regressed a database workload — a default-change mechanism for the frequency-inversion evidence, directly relevant to cpugov's experimental case. Upgrading kernels is the highest-value performance action most systems never take.
