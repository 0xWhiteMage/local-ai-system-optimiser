# Wave: entry 1577 (2026-12-24)

## 1577. decode frequency benefit is capped by external bandwidth while high frequency paradoxically reduces total energy by shortening runtime — sram-frequency analysis — https://arxiv.org/abs/2512.22066
- Grade: A- (systematic simulation-validated analysis)
- Bucket: frequency-scaling. The race-to-idle effect quantified for inference accelerators: high compute frequency can REDUCE total energy because shorter execution time shrinks static leakage more than dynamic power grows — optimal configurations sit at high frequency (1200-1400MHz) with small SRAM. Decode performance is bandwidth-capped but energy-optimal frequency is high, not low: power management intuition inverts again.
