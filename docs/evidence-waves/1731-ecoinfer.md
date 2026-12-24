# Wave: entry 1731 (2026-12-24)

## 1731. iteration-level gpu frequency control saves 21-25 percent energy with latency guarantees in llm serving — ecoinfer — https://www.mdpi.com/2079-9292/15/10/2139
- Grade: B+ (controlled measurement)
- Bucket: gpu-power. Where frequency control DOES pay: iteration-granular SM clock management captures the decode idle windows the power cap cannot reach. 21.5% average energy saving with SLO guarantees — corroborates that decode power optimization is a scheduling problem at sub-second granularity, not a static-cap problem.
