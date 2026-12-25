# Wave: entry 2667 (2026-12-25)

## 2667. apple silicon decode invariant to tuning flags because memory bandwidth bound: decode sits at 23.5 tok/s across every configuration while prefill responds 11-13 percent — threads affect prefill only — operator measurement sweep — https://blog.lightsoutlabs.ai/posts/running-qwen36-35b-a3b-on-a-32gb-m4-mac-mini/
- Grade: B+ (operator measurement)
- Bucket: hardware. Direct operator replication of the bandwidth bound decode principle on apple silicon: no configuration changes decode because nothing changes bandwidth. Prefill is the tunable phase. Threads matter only for prefill and oversubscribing e cores hurts. Operational validation that tuning effort should target prefill configuration and memory fit — decode is what the hardware is.
