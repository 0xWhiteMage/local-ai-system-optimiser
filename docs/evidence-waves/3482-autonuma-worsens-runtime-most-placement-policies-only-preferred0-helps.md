# Wave: entry 3482 (2026-12-26)

## 3482. autonuma load balancing worsens runtime under first touch interleave and localalloc policies showing improvement only with preferred0: the balancing machinery helps an already-biased layout not the common ones — measurement — https://arxiv.org/html/1908.01860v3

- Grade: B+ (controlled measurement)
- Bucket: numa. The autonuma inversion replicated: migration machinery adds overhead to placements that are already reasonable and helps only the degenerate all-on-one-node case. The knob's benefit is contingent on starting pathology — for well-placed workloads it is pure cost. Explains the contradictory operator reports.
