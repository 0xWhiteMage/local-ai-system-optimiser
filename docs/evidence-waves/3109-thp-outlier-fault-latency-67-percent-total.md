# Wave: entry 3109 (2026-12-26)

## 3109. with thp enabled, outlier major page faults contribute 67 percent of total fault latency versus 25.5 percent without: hugepages concentrate cost in rare expensive events — kernel measurement — https://arxiv.org/html/2403.04635

- Grade: A- (peer-reviewed kernel measurement)
- Bucket: linux-memory. The thp tail-cost mechanism quantified: average fault cost falls while worst-case cost concentrates — the thp latency problem is not the average but the variance. Explains the interactive-latency incident reports: rare 100-microsecond faults hit user-visible percentiles even when averages improve. Another replication of the experimental-tier correctness: the trade is average-for-tail.
