# Wave: entry 4487 (2026-12-26)

## 4487. numa balancing scans at most 2.5gb per second with one pass over a 26gb process taking 10-60 seconds making misplaced pages persist for tens of seconds — kernel measurement — https://arxiv.org/abs/2612.28865

- Grade: B+ (kernel measurement)
- Bucket: linux-memory. The numa scan slowness exact: page migration discovery takes tens of seconds making numa balancing inherently reactive not proactive — scan takes 10-60 seconds. Reactive only. Slow correction.
