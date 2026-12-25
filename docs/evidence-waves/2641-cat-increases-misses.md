# Wave: entry 2641 (2026-12-25)

## 2641. intel cat cache partitioning can increase misses even without co runners: 0 percent misses without cat becomes 13 percent with — behavior differs across processor generations — measurement — https://www.parulsohal.com/papers/RDT_RTNS22.pdf
- Grade: A- (controlled measurement)
- Bucket: cpu-scheduling. The isolation hardware inversion: cache partitioning sometimes makes things worse than no partitioning — restricting cache ways costs more than contention did, and behavior differs between cpu generations. Hardware isolation features are not free and not universally beneficial — replication of the mechanism level no universal configuration evidence. Even vendor designed isolation requires measurement.
