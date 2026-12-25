# Wave: entry 1875 (2026-12-25)

## 1875. eevdf versus cfs mixed: wakeup latency improved but request turnaround slightly regressed — scheduler generation comparison — liu thesis measurement — https://urn.kb.se/resolve?urn=urn%3Anbn%3Ase%3Aliu%3Adiva-205957
- Grade: B+ (systematic thesis measurement)
- Bucket: scheduling. Scheduler generations trade rather than improve uniformly: eevdf wins wakeup latency, cfs wins turnaround — consistent with the aws eevef regression evidence persisting across kernel generations. The default scheduler changed underneath every long-lived deployment: performance comparisons across kernel upgrades confound scheduler generation with everything else.
