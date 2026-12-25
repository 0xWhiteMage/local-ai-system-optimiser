# Wave: entry 2121 (2026-12-25)

## 2121. oracle vendor-documents thp causing node restarts in rac environments: recommends disabling while standard hugepages remain recommended — vendor documentation — https://docs.oracle.com/en/database/oracle/oracle-database/21/ladbi/restrictions-for-hugepages-and-transparent-hugepages-configurations.html
- Grade: A (vendor documentation)
- Bucket: memory-management. The thp vendor-warning catalog completed: oracle documents delays severe enough to restart cluster nodes. Combined with redis (fork copy-on-write latency) and pre-8.0 mongodb (non-contiguous access), three major database vendors independently warn against thp — while mongodb 8.0's reversal shows the answer is allocator-version-dependent. The correct generalization: thp interacts with application memory behavior, and the interaction is measurable per workload.
