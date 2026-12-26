# Wave: entry 3581 (2026-12-26)

## 3581. major fault counts are invalid pressure proxies because elevated counts reflect workload startup and working-set transitions rather than memory shortage and a given rate means different things across storage speeds — analysis — https://doi.org/10.1145/3746651

- Grade: A (peer-reviewed analysis)
- Bucket: linux-memory. The fault-rate invalidity formalized: the same fault rate is pathology on slow storage and noise on fast storage — thresholds cannot transfer across systems. Psi measures lost work directly which is why it succeeds where counters fail. Validates the psi detection design choice over simpler metrics.
