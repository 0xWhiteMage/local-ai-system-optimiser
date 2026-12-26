# Wave: entry 3048 (2026-12-26)

## 3048. transparent page placement makes cxl tiered memory within 1 percent of ideal, 18 percent better than default linux: meta fleet measurement, patches merged into kernel 5.18 — production measurement — https://dl.acm.org/doi/10.1145/3582016.3582063

- Grade: A (peer-reviewed production measurement)
- Bucket: linux-memory. The tiering gap quantified on a production fleet: default linux placement leaves 18 percent on the table when memory spans speed tiers, and the fix is proactive demotion to preserve fast-tier headroom plus prompt promotion of hot pages. Evidence that the kernel default is wrong for tiered memory and that the correct policy is workload-shaped — the merged upstream machinery is opt-in infrastructure, not a default.
