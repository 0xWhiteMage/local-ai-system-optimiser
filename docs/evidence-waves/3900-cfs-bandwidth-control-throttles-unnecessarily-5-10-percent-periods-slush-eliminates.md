# Wave: entry 3900 (2026-12-26)

## 3900. cfs bandwidth control unnecessarily throttles in 5-10 percent of periods even when cpu capacity is available: fairness accounting artifacts cost real performance — measurement — https://rakeshk.folk.ntnu.no/pubs/SBACPAD22.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-cpu. The cgroup cpu throttling artifact quantified: bandwidth control can throttle processes that have spare capacity because accounting windows create false debt — cpu quota enforcement has false positives. Container cpu limits cost more than their arithmetic suggests. Cpu isolation machinery is imperfect.
