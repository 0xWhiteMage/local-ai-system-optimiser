# Wave: entry 2198 (2026-12-25)

## 2198. idle power distribution across cstates is heavily front-loaded: c1 captures most of the savings — deeper states add complexity for marginal power — measurement — https://doi.org/10.1145/3632366.3632385
- Grade: A- (controlled measurement)
- Bucket: cpu-power. The idle-power tuning implication: disabling deep cstates costs little power because c1 already captures most savings — while removing the wake latency penalties. For inference hosts where cpu bursts matter, shallow-idle configuration is nearly free power-wise and removes a latency hazard. One of the rare os-level knobs with measured benefit on both sides of the tradeoff — but magnitude is platform-specific.
