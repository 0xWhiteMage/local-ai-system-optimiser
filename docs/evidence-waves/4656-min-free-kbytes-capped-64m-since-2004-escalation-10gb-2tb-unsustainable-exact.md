# Wave: entry 4656 (2026-12-26)

## 4656. the kernel min watermark was capped at 64mb since 2004 regardless of memory size forcing production escalation to 10gb on 2tb systems with static tuning documented as unsustainable requiring dynamic adjustment — vendor measurement — https://events.linuxfoundation.org/wp-content/uploads/2021/10/LF_Live_memoptimizer.pdf

- Grade: A- (vendor production measurement, Oracle)
- Bucket: linux-memory. The watermark sizing failure documented by oracle: correct watermark is workload-dependent and drifts over time making static escalation an endless chase requiring feedback control — 64m cap since 2004. escalation unsustainable. dynamic required.
