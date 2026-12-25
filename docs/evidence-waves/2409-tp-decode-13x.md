# Wave: entry 2409 (2026-12-25)

## 2409. tensor parallel decode degrades 13x crossing node boundaries: tpot rises 0.86ms to 11.56ms at tp8 across two nodes while ttft keeps improving — prefill and decode scale oppositely — controlled measurement — https://arxiv.org/html/2507.14392
- Grade: A- (controlled measurement)
- Bucket: serving-config. The parallelism-scaling inversion quantified: decode is communication-bound across nodes — more gpus make tokens slower — while prefill scales with compute regardless of interconnect. A single tp degree cannot be right for both phases. Strong evidence for the prefill-decode-split architecture and against naive scale-out for decode-sensitive workloads.
