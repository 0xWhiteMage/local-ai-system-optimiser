# Wave: entry 2649 (2026-12-25)

## 2649. laptop gpu battery power ceiling throttles inference to 45 percent of tgp: battery operation imposes sustained 35w ceiling versus 75w plugged in — measurement — https://arxiv.org/html/2603.23640v2
- Grade: B+ (controlled measurement)
- Bucket: thermal. Platform power state determines inference throughput on laptops: battery operation halves available gpu power. Mobile inference benchmarks must report power source — another measurement context variable that silently dominates results. Cross platform comparisons are invalid without power state control.
