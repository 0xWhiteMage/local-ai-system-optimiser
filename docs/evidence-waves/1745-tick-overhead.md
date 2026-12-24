# Wave: entry 1745 (2026-12-24)

## 1745. timer interrupt overhead measured 0.5-1.5 percent at 1000hz, linearly proportional to tick rate — but contradictory methodologies disagree by an order of magnitude depending on loop structure — context-switch measurement study — https://doi.org/10.1145/1281700.1281704
- Grade: B+ (peer-reviewed with honest contradiction)
- Bucket: measurement-methodology. Even the fundamental tick-overhead measurement resists consensus: same machine, two methodologies, order-of-magnitude disagreement — because cache-state interference is workload-shaped. Parallel jobs amplify the effect as one late thread holds all peers. OS noise is real but its magnitude is unmeasurable-in-general — another instance of measurement validity being workload-bound.
