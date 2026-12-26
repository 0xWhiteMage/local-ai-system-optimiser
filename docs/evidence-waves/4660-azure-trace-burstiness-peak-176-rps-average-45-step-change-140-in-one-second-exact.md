# Wave: entry 4660 (2026-12-26)

## 4660. production llm serving shows average 45 rps with peaks of 176 rps and one-second step changes of 140 rps making burst amplitude 4x the mean and mean-provisioned capacity structurally insufficient — production trace — https://aclanthology.org/2026.findings-acl.1946.pdf

- Grade: A- (production trace measurement, Azure)
- Bucket: serving. The burst amplitude quantified: production load varies 4x within seconds making capacity provisioning for the mean a guarantee of periodic overload — 4x in one second. mean wrong. headroom or queue.
