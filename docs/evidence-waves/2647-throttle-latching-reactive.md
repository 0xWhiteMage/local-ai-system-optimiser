# Wave: entry 2647 (2026-12-25)

## 2647. built in thermal throttling is reactive and preset on edge socs: frequencies recover only after restart in some implementations, staged clock reductions consume shared thermal headroom — measurement 150 minute sustained — https://arxiv.org/abs/2610.00267
- Grade: A- (controlled measurement)
- Bucket: thermal. The thermal management behavioral evidence: throttling is not proportional control — it is staged, reactive, and sometimes latching. Sustained inference degrades nonlinearly and recovery is implementation dependent. Thermal capacity planning must account for sustained not peak behavior — validates the sustained versus burst measurement methodology requirement.
