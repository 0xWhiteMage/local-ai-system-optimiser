# Wave: entry 3768 (2026-12-26)

## 3768. intel rapl power capping is not a hard cap but maintains average power over a time window: memory-intensive workloads with unstable power profiles show significant overshoots — measurement — https://perso.ens-lyon.fr/laurent.lefevre/pdf/ICA3PP2024_Ostapenco_Lefevre.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: intelpowercap. Direct evidence on the experimental intelpowercap tier: rapl enforcement is windowed-average not instantaneous so inference power spikes pass through the cap — the mechanism enforces energy budget not power limit. Effective capping ranges are hardware-specific and do not match documented register minimums. Power-cap behavior cannot be assumed from the interface contract. Experimental placement confirmed correct.
