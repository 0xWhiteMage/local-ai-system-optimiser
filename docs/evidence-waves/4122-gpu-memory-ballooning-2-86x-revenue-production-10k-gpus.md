# Wave: entry 4122 (2026-12-26)

## 4122. gpu memory ballooning raises revenue per gpu 2.86x by converting idle capacity into billable tokens in production across 10000+ gpus: memory management is the revenue lever — measurement — https://web.cs.ucla.edu/~harryxu/papers/prism-osdi26.pdf

- Grade: A+ (osdi production deployment)
- Bucket: serving. The gpu memory management value quantified at production scale: dynamic memory redistribution across models converts static overprovisioning into billable capacity making memory management the primary cost lever — gpu memory is underutilized by static allocation. Memory elasticity is revenue. Ballooning pays for itself.
