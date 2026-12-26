# Wave: entry 4794 (2026-12-26)

## 4794. shenango-style systems suffer tail latencies up to 235x under colocation because microsecond-scale interference compounds making colocated tail behavior catastrophic without core-level isolation — measurement — https://www.usenix.org/sites/default/files/cdn/osdi20-fried.pdf

- Grade: A- (peer-reviewed measurement, OSDI)
- Bucket: linux-memory. The colocation tail explosion: interference at microsecond scales amplifies to 235x tail inflation making shared-core latency-critical serving structurally unsafe — 235x tail. compounding. isolation required.
