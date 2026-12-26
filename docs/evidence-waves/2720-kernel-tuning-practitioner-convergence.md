# Wave: entry 2720 (2026-12-26)

## 2720. linux kernel tuning for ai servers practitioner guide: cpu governor performance worth 5-15 percent ttft on serving boxes, numa awareness the other big win, everything else rounding error unless measured — operational guidance — https://kentino.com/pages/linux-kernel-tuning-for-ai-servers-what-actually-moves-the-needle

- Grade: C+ (practitioner guidance, honest scoping)
- Bucket: cpufreq. Practitioner convergence on the same small lever set: governor and numa are the two big wins, everything else is rounding error — with the correct caveat structure (training boxes at sustained utilization care less because cpus are loaded anyway; the win is on inference servers that idle between requests and must ramp instantly). The ramp-latency mechanism matches the research evidence: bursty inference is the workload shape governors serve worst.
