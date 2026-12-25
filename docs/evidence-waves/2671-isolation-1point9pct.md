# Wave: entry 2671 (2026-12-25)

## 2671. cpu isolation benefits parallel applications measurably even at modest scale: 1.91 percent improvement in bulk synchronous workload, irq context dominates residual noise on isolated cores — measurement — https://acm-stag.literatumonline.com/doi/10.1177/1094342013477892
- Grade: B+ (peer-reviewed measurement)
- Bucket: cpu-scheduling. Cpu isolation benefit quantified: measurable but single digit percentages — worthwhile for latency sensitive work but not transformative. Most residual noise on isolated cpus is irq context — isolation incompletely implemented without irq affinity. Validates irq affinity interactions with isolation.
