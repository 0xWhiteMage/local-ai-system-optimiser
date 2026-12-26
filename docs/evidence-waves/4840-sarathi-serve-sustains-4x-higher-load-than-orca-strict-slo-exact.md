# Wave: entry 4840 (2026-12-26)

## 4840. sarathi-serve sustains up to 4.0x higher load than orca and 3.7x than vllm under strict latency slos because stall-free scheduling eliminates decode interference making scheduler design the capacity multiplier — measurement — https://doi.org/10.1145/3759441.3759444

- Grade: A (peer-reviewed measurement, OSDI lineage)
- Bucket: serving. The scheduler capacity multiplier: chunking strategy alone quadruples sustainable load at fixed slo making serving capacity software-determined not hardware-determined — 4x same hardware. scheduler-owned. definitive.
