# Wave: entry 3793 (2026-12-26)

## 3793. proactive parallel memory reclaim reduces application response time 43.6 percent versus the default kernel path on production mobile devices: reclaim timing matters more than reclaim volume — measurement — https://www.usenix.org/system/files/atc25-li-wentong.pdf

- Grade: A+ (production measurement)
- Bucket: linux-memory. Production validation that reclaim timing is the lever: shrinking pages proactively before pressure and using device-friendly write patterns beats reactive reclaim — original memory management forces cold-launch-equivalent response times. The mechanism improvements are kernel-level not configuration-level though. Users cannot tune their way to proactive reclaim.
