# Wave: entry 2354 (2026-12-25)

## 2354. occupancy normalization denominators differ 5x: architectural limit versus kernel resource cap — both correct but answer different questions — hopper analysis — https://arxiv.org/abs/2609.12923
- Grade: A- (systematic metric analysis)
- Bucket: methodology. The utilization-metric anatomy: kernels with tiny resource caps can be near-saturated while reading 12 percent of architectural occupancy. Neither number is wrong — they're different questions. Practitioner confusion is structural: the scalar metric cannot convey which denominator. Monitoring-driven tuning decisions need explicit normalization awareness.
