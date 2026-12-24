# Wave: entry 1568 (2026-12-24)

## 1568. application response time degrades significantly beyond 90 percent memory utilization: the paging threshold is sharp not gradual — virtualized tpc-c measurement — https://www.comp.nus.edu.sg/~hebs/pub/Hotplug-tpds.pdf
- Grade: A (peer-reviewed controlled measurement)
- Bucket: memory-pressure. The 90% memory cliff: transaction response times hold steady then degrade significantly once memory utilization crosses 90% — major page faults surge as paging begins. Memory headroom is not linear slack: the last 10% of memory capacity is operationally unavailable. Capacity planning at >90% utilization is planning to thrash.
