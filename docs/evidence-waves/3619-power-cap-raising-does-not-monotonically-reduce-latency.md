# Wave: entry 3619 (2026-12-26)

## 3619. increasing gpu power cap from 150w to 250w does not monotonically reduce latency: more power can yield worse or unchanged latency because decode workloads cannot convert power into speed — measurement — https://arxiv.org/html/2604.09611

- Grade: B+ (controlled measurement)
- Bucket: energy. The power-latency decoupling documented: power is not a performance knob for memory-bound work — extra watts are consumed without benefit. Confirms the power-cap illusion from the latency side. Power allocation should be minimized for decode-oriented serving rather than maximized for headroom.
