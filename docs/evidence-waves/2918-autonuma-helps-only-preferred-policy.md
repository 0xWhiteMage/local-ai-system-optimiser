# Wave: entry 2918 (2026-12-26)

## 2918. autonuma worsens runtime for first-touch interleave and localalloc policies but improves preferred: the balancing correction only helps when initial placement is deliberately wrong — database analytics measurement — https://arxiv.org/html/1908.01860v3

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The autonuma interaction mapped: dynamic correction helps only the policy that starts wrong — for every reasonable static policy it is pure cost. The kernel feature exists to fix bad placement, which means its value is negative wherever placement was already sensible. Static placement is a decision the administrator must make; autonuma is a bet that they made it badly.
