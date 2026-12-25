# Wave: entry 1859 (2026-12-25)

## 1859. compaction tail catastrophe quantified: memcached median latency degrades 22x and p99.999 by 10000x during compaction — the vendor database warnings measured — wisconsin datacenter os study — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf
- Grade: A- (systematic measurement, worst-case methodology disclosed)
- Bucket: memory-management. The reason oracle/redis/mongodb warn against thp, quantified: compaction events define service tail latency with thousandfold tail spikes. This is the missing magnitude in the compaction debate — the KFD eviction freeze (30-79s) and the general latency catastrophe (10000x tail) are the same mechanism hitting different victims. Inference servers allocating hugepages under fragmentation pay this tax invisibly in tail latency.
