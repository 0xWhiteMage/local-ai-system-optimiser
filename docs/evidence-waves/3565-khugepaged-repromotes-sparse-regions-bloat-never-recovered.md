# Wave: entry 3565 (2026-12-26)

## 3565. khugepaged promotes sparsely populated regions back to huge pages after applications free memory: memory bloat generated in aggressive phases remains unrecovered even after the workload releases it — measurement — https://apanwariisc.github.io/publications/asplos-2019-hawkeye/hawkeye-asplos19.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The thp bloat ratchet documented: freeing memory breaks huge pages but khugepaged reassembles them around sparse survivors — the memory saving never materializes. Redis workload demonstration: rss returns to bloated levels despite 80 percent deletion. Thp memory overhead is a one-way accumulation under realistic allocate-free-reallocate cycles.
