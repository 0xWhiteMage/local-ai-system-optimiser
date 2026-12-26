# Wave: entry 3695 (2026-12-26)

## 3695. the standard fragmentation index does not consider unmovable pages so it cannot measure how hard fragmentation is to repair: a few misplaced unmovable pages create permanent fragmentation invisible to the metric — measurement — https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The fragmentation measurement blindness documented: sparse pollution creates more damage than concentrated pollution at identical unmovable-page counts because each polluted pageblock is separately unrecoverable — distribution matters not just quantity. Fragmentation severity requires the unmovability index. Kernel metrics mislead operators.
