# Wave: entry 3822 (2026-12-26)

## 3822. gb10 clock ceiling replicated across dgx spark and asus gx10: a 2200mhz cap cuts gpu power 36 percent and eliminates thermal throttling while decode stays within 1 percent noise — measurement — https://github.com/agjs/gb10-clock-cap

- Grade: A- (cross-system replication)
- Bucket: power-thermal. PROMOTION-GRADE for clock ceilings: the strongest evidence yet — two independent gb10 systems, full clock sweep, knee identified at 2200, mechanism explained by memory-bound decode versus compute-bound prefill, and the honest caveat that decode-only benchmarks mislead for long-context work (prefill pays the whole cost at +3.9-13 percent). Stock is power-limited to 2455 not the 3003 spec. The cap is validated as a bounded tradeoff with quantified downside — exactly the promotion shape. Still user-workload-dependent because prefill cost is real.
