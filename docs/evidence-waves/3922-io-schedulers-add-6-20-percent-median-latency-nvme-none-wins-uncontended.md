# Wave: entry 3922 (2026-12-26)

## 3922. io schedulers add measurable cost on fast nvme: mq-deadline and kyber add 6 percent median latency while bfq adds up to 20 percent versus none — measurement — https://doi.org/10.1145/3599691.3603400

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-io. The io scheduler overhead quantified on modern storage: when devices serve requests in microseconds the scheduler itself becomes measurable latency — none wins unless contention requires fairness. Scheduler choice is a contention-management decision not a performance feature. Fast storage makes scheduling visible.
