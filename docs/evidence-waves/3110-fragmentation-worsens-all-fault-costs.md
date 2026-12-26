# Wave: entry 3110 (2026-12-26)

## 3110. page fault costs are significantly worse on fragmented systems for all workloads: the best-case fresh-boot measurements systematically understate production costs — kernel tracing measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A (peer-reviewed kernel measurement)
- Bucket: linux-memory. The fragmentation-fault coupling documented: fault handling on aged systems costs more because memory management decisions get harder — allocation, zeroing, and migration all degrade. Direct replication of dumazet fragmentation truth with the cost mechanism nailed: benchmark systems unrepresent production systems structurally. Memory management benchmarks must age their systems.
