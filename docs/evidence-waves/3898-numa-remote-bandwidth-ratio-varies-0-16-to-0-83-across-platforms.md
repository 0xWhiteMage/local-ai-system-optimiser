# Wave: entry 3898 (2026-12-26)

## 3898. numa remote bandwidth penalties vary from 16 percent to 83 percent of local bandwidth across platforms of the same processor generation: numa cost is platform-specific not architecture-general — measurement — https://arxiv.org/pdf/2106.08026

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The numa penalty variance quantified: two haswell systems differ 5x in remote access cost — interleaving or localizing decisions cannot transfer across machines without measurement. Numa tuning requires per-platform validation. Topology policy is hardware-instance-specific.
