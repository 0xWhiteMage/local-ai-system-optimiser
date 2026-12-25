# Wave: entry 2205 (2026-12-25)

## 2205. serving systems cannot maximize gpu compute and kv cache utilization simultaneously: measured 33-64 percent compute versus 79-88 percent kvc across four engines — fcfs trades one for the other — measurement — https://dl.acm.org/doi/10.1145/3832810.3832922
- Grade: A- (cross-engine measurement)
- Bucket: serving-config. The serving-efficiency ceiling mechanized: the two utilization dimensions conflict — filling the kv cache leaves compute slack and vice versa. All major engines sit in this compromise space. Observed utilization below theoretical is structural, not implementation failure. Slo-driven batching must pick which resource to prioritize — yet another no-single-optimum dimension.
