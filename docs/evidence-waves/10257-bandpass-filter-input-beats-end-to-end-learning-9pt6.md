# Wave: entry 10257 (2026-12-26)

## 10257. Controlled preprocessing experiment for EEG dementia classification: models typically rely on broadband signals including frequency components irrelevant to the disease — a simple 1-13 Hz bandpass filter covering delta, theta and alpha bands substantially improves performance over raw input, yielding a 9.6 percent increase in subject-level macro F1. Input restriction beats end-to-end learning when the irrelevant-band noise swamps the relevant-band signal: the network must learn to ignore what a filter removes for free, and learning-to-ignore costs capacity and data. Domain knowledge applied at the input is the cheapest compute in the pipeline — no training cost, no inference cost, immediate gain. Matches the tactile-subtraction and foveated evidence: input-side structure exploitation keeps beating model-side sophistication. Before scaling models on sensor data, audit what fraction of the input bandwidth is task-relevant; filtering the rest is free accuracy. https://arxiv.org/abs/2612.40004

- Grade: A
- Bucket: correctness-validation
