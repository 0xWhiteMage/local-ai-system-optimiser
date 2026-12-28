# Wave: entry 9752 (2026-12-26)

## 9752. Benchmark measurement of coding agents on historical repository cleanups: 56.8% of first-round patches removed every required target, but among patches passing the safety gate 81.6% contained additional deletions flagged as excess — a manual audit found both legitimate cleanups the reference patch missed AND changes that broke public APIs, in the same excess set. Reference-patch scoring is blind in both directions: full credit can hide API-breaking over-deletion, and excess flags can hide correct deletions the maintainer never made. Finding obsolete code and knowing when to stop are distinct skills, and neither is measured by agreement with a historical patch. https://arxiv.org/abs/2612.39207

- Grade: A-
- Bucket: correctness-validation
