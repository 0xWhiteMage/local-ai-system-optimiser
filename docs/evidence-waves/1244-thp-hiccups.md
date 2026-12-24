# Wave: entry 1244 (2026-12-24)

## 1244. thp hiccups reach 4.7 seconds in production; unresponsive servers traced to khugepaged — making huge pages actually useful — https://dl.acm.org/doi/epdf/10.1145/3173162.3173203
- Grade: A (peer-reviewed, production incident evidence)
- Bucket: thp. Production THP pathology documented: khugepaged consumed enough CPU to freeze servers — even ps appeared frozen — with measured hiccups up to 4.7 seconds. Disabling hugepages solved it. The latency-sensitive-application case against THP always-on rests on measured production incidents, not theory.
