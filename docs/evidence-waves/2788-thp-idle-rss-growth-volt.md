# Wave: entry 2788 (2026-12-26)

## 2788. thp causes idle process rss to grow to virtual size: 50gb versus 21gb normal, hundreds of megabytes paged in during quiescence with zero user faults — production incident — https://www.voltactivedata.com/blog/2015/07/getting-around-transparent-huge-pages-trap-linux/

- Grade: B+ (production incident reproduction)
- Bucket: linux-memory. The thp rss amplification mechanism documented with a reproducer: khugepaged paging in untouched buffers during idle periods — memory pressure appears where none exists, and monitoring reads phantom growth. Another production database incident class in the thp counter-evidence file — the experimental tier keeps being the correct tier.
