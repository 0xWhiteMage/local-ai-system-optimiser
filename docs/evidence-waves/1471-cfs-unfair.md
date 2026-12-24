# Wave: entry 1471 (2026-12-24)

## 1471. cfs share distribution fluctuates 0.5-1.0x around ideal on oversubscribed cores: cumulative lag reaches seconds within ten seconds — many-core fairness measurement — https://www.computer.org/csdl/journal/td/2019/01/08400397/17D45X2fUEU
- Grade: A (peer-reviewed controlled measurement)
- Bucket: scheduling. CFS fairness is approximate under contention: 20 equal-weight threads on 16 cores receive per-second CPU shares fluctuating 0.5-1.0x the ideal 0.8 — with cumulative lag reaching whole seconds within 10 seconds. Thread-count-oversubscribed inference (a measured failure mode in this ledger) hits exactly this regime: the scheduler's fairness mechanism itself adds variance when threads exceed cores.
