# Wave: entry 2621 (2026-12-25)

## 2621. ksm copy on write breaks impose cpu overhead beyond scanning: shared page breaks cost proportional to write activity on merged pages — measurement — https://doi.org/10.1109/hipc.2013.6799096
- Grade: B+ (controlled measurement)
- Bucket: memory-management. The hidden second cost of memory deduplication: merging saves memory until someone writes — then every write pays copy cost. Write heavy workloads on merged pages pay back the savings. Inference weight memory is read mostly so this matters less, but scratch and kv memory write constantly — ksm on inference hosts is wrong in both directions.
