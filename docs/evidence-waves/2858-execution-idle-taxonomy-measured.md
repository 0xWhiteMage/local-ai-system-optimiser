# Wave: entry 2858 (2026-12-26)

## 2858. the energy cost of execution-idle in gpu clusters: in-program idle intervals are a distinct state from deep idle with distinct cost — allocated and resident but near-zero activity — taxonomy and measurement — https://arxiv.org/abs/2604.04745

- Grade: A- (peer-reviewed measurement)
- Bucket: power-energy. The idle taxonomy formalized: execution-idle — program resident, activity zero — is the serving-relevant state and costs differently from deep idle because dvfs state persists. Idle-power accounting that treats idle as one state mismeasures: the energy cost of waiting-for-work depends on what is resident, which is why the parking tax scales with context count not memory.
