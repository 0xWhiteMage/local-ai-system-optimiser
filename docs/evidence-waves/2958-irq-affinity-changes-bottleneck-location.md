# Wave: entry 2958 (2026-12-26)

## 2958. flow and application affinity decisions change which part of the network receive path becomes the bottleneck: affinitization has significant impact and the bottleneck itself moves with placement — esnet measurement — https://www.es.net/assets/pubs_presos/FGCS-Hanford.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: networking. The placement-bottleneck interaction: irq and application affinity do not just affect performance — they relocate what the performance limiter is, invalidating bottleneck analysis done under one placement for another. 144 combinations in a 12-core system means configuration search space exceeds what intuition covers. Network tuning is a placement problem before it is a parameter problem.
