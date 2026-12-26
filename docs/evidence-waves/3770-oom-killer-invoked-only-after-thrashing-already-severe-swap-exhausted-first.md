# Wave: entry 3770 (2026-12-26)

## 3770. the linux oom killer fires only after swap is nearly exhausted meaning the system has already suffered severe thrashing: the protection mechanism activates after the damage it should prevent — measurement — https://doi.org/10.1145/3361525.3361534

- Grade: A- (peer-reviewed measurement)
- Bucket: oom. Direct evidence on the experimental oom tier: the killer is last-resort by design so memory thrashing degrades latency-critical work long before any victim is selected — tuning cannot fix the structural ordering without changing what oom means. User-assisted killers exist in research but production linux keeps the thrash-first ordering. Confirms oom configuration is genuinely experimental with no safe universal answer.
