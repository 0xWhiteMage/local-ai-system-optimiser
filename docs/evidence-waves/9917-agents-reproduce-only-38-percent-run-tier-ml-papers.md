# Wave: entry 9917 (2026-12-26)

## 9917. RECLAIM benchmark of 100 NeurIPS 2025 papers with reproduction targets, success criteria, and GPU-hour budgets fixed in advance, graded from logs rather than agent reports: the best agent reproduces only 38 percent of Run-tier papers (code, data, AND weights released), 27 percent at Retrain tier, and 15 percent at Reimplement tier where every agent does worst. Failed attempts use on average only 29 percent of budget — most agents STOP with budget remaining rather than being resource-limited. The most common error is writing the method without checking any part against the paper numbers, in 63 of 400 runs. Published ML results are largely non-reproducible even given full artifacts and unlimited-ish compute: the bottleneck is verification discipline, not capability — agents do not compare their outputs against the target numbers. Reproducibility failure is behavioral before it is technical. https://arxiv.org/abs/2609.28850

- Grade: A
- Bucket: correctness-validation
