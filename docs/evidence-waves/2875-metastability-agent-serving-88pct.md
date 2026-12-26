# Wave: entry 2875 (2026-12-26)

## 2875. cache pressure becomes a trap: a ten-minute surge reduced goodput 88 percent over the following hour — service remains degraded after load returns to previously sustained levels — population-cache feedback metastability — https://arxiv.org/abs/2611.02543

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The metastable failure mode documented: agent serving can latch into degraded states that persist after the trigger ends — prefix-cache reuse is a positive feedback loop that a surge can permanently break. Capacity planning based on steady-state load misses the hysteresis: the system does not recover when the surge does. Admission control is protection against state, not just load.
