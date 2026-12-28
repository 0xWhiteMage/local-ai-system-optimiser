# Wave: entry 9949 (2026-12-26)

## 9949. DiffContext analysis of context compression across twelve configurations spanning three datasets and five compressors: a fixed retention budget discards essential evidence in one input while retaining redundant passages in another — harm is input-dependent, so any uniform budget is simultaneously too aggressive and too conservative. Per-input budget selection with frozen compressor and task model, calibrated offline with finite-sample guarantees on population harm rate, delivers meaningful token savings at controlled harm. Uniform compression budgets are a category error: the correct budget varies per input by large factors, and fixed-budget evaluation averages away the inputs where compression destroyed the answer. Compression deployment requires per-input harm estimation with calibration guarantees, not a budget chosen on aggregate accuracy — aggregate measures hide the concentrated harm exactly where compression fails. https://arxiv.org/abs/2612.28907

- Grade: A-
- Bucket: memory-hierarchy
