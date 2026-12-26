# Wave: entry 4535 (2026-12-26)

## 4535. hugepage fault latency drops to 13 microseconds without zeroing versus 465 with representing 35x difference making security zeroing almost the entire cost — measurement — https://apanwariisc.github.io/publications/asplos-2019-hawkeye/hawkeye-asplos19.pdf

- Grade: A- (peer-reviewed measurement, ASPLOS)
- Bucket: linux-memory. The zeroing tax isolated: removing zeroing eliminates 97 percent of hugepage fault cost making the penalty security-policy not architecture — zeroing is 97 percent. 13us without. Security cost.
