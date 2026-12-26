# Wave: entry 4040 (2026-12-26)

## 4040. numa data-thread association breaks when threads migrate because the os cannot move data with threads: memory placement correctness requires pinning both threads and data permanently — measurement — https://memtt.github.io/numaprof/downloads/2018-09-numaprof-eurpar-coloc-paper.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The numa binding requirement documented: memory placement is only coherent when threads never migrate making any scheduler freedom a numa-locality violation — first-touch locality is destroyed by routine scheduling. Numa correctness requires static binding. Scheduler freedom is locality poison.
