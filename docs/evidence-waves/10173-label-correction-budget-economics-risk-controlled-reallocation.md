# Wave: entry 10173 (2026-12-26)

## 10173. Risk-controlled batch correction of weak labels with explicit budget economics: errors in shared weak-label tables affect search results, aggregate counts and training data, and a curator must choose which records to review and which labels to change within budget. Key structural finding: each error found during review supports the original proposal, yet a manual repair leaves one fewer error for the automatic update to correct — testing the original batch can therefore exceed a prescribed risk limit even in large tables. Review and automatic correction are coupled, not additive: manual fixes consume exactly the errors automation would have corrected, so naive review-then-automate pipelines double-count capacity. Optimizing the stopping rule subject to bounded probability of non-improving changes, and reallocating unused review capacity across tables, yields more net corrections than fixed allocations. Data-quality investment is a portfolio-allocation problem with coupled instruments — measurement effort and correction effort compete for the same errors. https://arxiv.org/abs/2607.29400

- Grade: A
- Bucket: measurement-validity
