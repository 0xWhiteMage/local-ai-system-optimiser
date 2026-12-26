# Wave: entry 2880 (2026-12-26)

## 2880. full clock sweep with energy measurement on gb10: 1900 mhz is the energy optimum 24 percent less energy for 4 percent more time, fan never reaches top speed, uncapped costs 170wh versus 129 — detailed sweep measurement — https://github.com/evanwtf/local-llm/blob/main/docs/clock-cap-1319/README.md

- Grade: B+ (controlled sweep measurement)
- Bucket: gb10-power. The energy-optimal clock is below the decode-neutral clock: 2200 is the performance knee but 1900 is the energy knee — energy per unit work keeps improving below the point where latency starts costing. Two different correct answers depending on whether the objective is time or energy. Also documented: fan behavior is nonlinear with thermal headroom, so sustained quiet operation is itself a clock-cap benefit.
