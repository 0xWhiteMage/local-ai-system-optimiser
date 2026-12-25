# Wave: entry 2430 (2026-12-25)

## 2430. synthetic gpu stress tests miss over 60 percent of defective devices: silent data corruption is data dependent and unit specific, arises with aging, evades ecc — production measurement — https://www.usenix.org/system/files/osdi26-zheng.pdf
- Grade: A (osdi peer-reviewed, production cluster)
- Bucket: hardware. The gpu-reliability measurement trap: health checks don't work — defective units pass general stress tests then corrupt real workloads. Sdcs arise in aged hardware, not just factory defects, and ecc doesn't catch logic-level flips. Long-running inference accuracy degradation can be hardware aging — invisible to every standard diagnostic. Operational guidance input: correctness anomalies under sustained service warrant hardware suspicion.
