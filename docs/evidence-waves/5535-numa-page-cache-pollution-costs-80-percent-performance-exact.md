# Wave: entry 5535 (2026-12-26)

## 5535. page cache filling the local numa node forces remote allocation dropping application performance 80 percent in extreme cases while zone reclaim limits degradation to 30 percent making local node cache pollution a first order numa hazard — production measurement kernel discussion — https://lkml.iu.edu/hypermail/linux/kernel/2512.1/02793.html

- Grade: B+ (production measurement, kernel discussion)
- Bucket: numa-evidence. HIGH VALUE the numa cache pollution exact: page cache can destroy numa locality making cache reclaim policy a performance critical numa decision — production measured.
