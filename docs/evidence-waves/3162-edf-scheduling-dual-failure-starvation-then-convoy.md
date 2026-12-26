# Wave: entry 3162 (2026-12-26)

## 3162. deadline scheduling in heterogeneous inference shows two distinct failure modes: initial starvation of long requests followed by convoy formation for short ones — both miss deadlines — measurement — https://arxiv.org/html/2409.17264v5

- Grade: B+ (controlled measurement)
- Bucket: serving. The scheduling failure taxonomy documented: naive priority in either direction fails — absolute slack misleads because equal slack means unequal risk across different work sizes. Relative-slack scheduling exists because the failure is structural, not parametric. Another replication that serving scheduling must be workload-shape-aware continuously.
