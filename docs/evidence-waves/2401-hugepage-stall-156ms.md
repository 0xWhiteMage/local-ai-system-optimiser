# Wave: entry 2401 (2026-12-25)

## 2401. hugepage allocation latency spikes reach 156ms in linux from migration behavior: illumimator measurement across iterations — peer-reviewed — https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf
- Grade: A (asplos peer-reviewed)
- Bucket: memory-management. The tail-latency cost of hugepage management quantified at peer-review grade: allocation stalls reach 156ms — catastrophic against inference latency targets. Hugepage systems trade mean performance for tail risk unless the OS management is configured. Supports both the thp experimental tier and the compaction evidence: the feature needs management to be safe.
