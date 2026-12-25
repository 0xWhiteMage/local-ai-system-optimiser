# Wave: entry 2148 (2026-12-25)

## 2148. governor sampling period is orders of magnitude larger than burst lifetime: 10ms decisions versus microsecond packet bursts — ondemand meets only 18-57 percent of latency slos — measurement — https://dl.acm.org/doi/fullHtml/10.1145/3466752.3480098
- Grade: A- (controlled measurement)
- Bucket: cpu-power. The timescale mismatch quantified: dvfs cannot track burst-shaped workloads structurally — the control loop is slower than the phenomenon it controls. For inference's bursty cpu phases (tokenization, scheduling, networking between gpu calls), the governor is always reacting to the previous burst. Steady-frequency configurations exist precisely because feedback control cannot work at these timescales.
