# Wave: entry 2714 (2026-12-26)

## 2714. oracle reverses thp guidance for ai database on uek7 plus kernels: set madvise, not disable as was recommended in prior releases — vendor documentation — https://docs.oracle.com/en/database/oracle/oracle-database/26/cwlin/configuring-operating-systems-for-oracle-grid-infrastructure-on-linux/restrictions-for-hugepages-and-transparent-hugepages-configurations.html

- Grade: A (vendor documentation)
- Bucket: linux-memory. The second major vendor reversal: oracle's current database documentation now prescribes madvise where prior releases prescribed disable — joining mongodb 8.0's reversal. Two of the most-cited disable-thp authorities now recommend madvise, while couchbase still requires disable and oracle's own preinstallation rpm enforces the recommendation. The vendor consensus is not converging on an answer — it is converging on per-version allocator-dependent guidance, which is the experimental-tier shape exactly.
