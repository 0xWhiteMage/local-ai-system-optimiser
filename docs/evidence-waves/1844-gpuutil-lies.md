# Wave: entry 1844 (2026-12-25)

## 1844. gpu-util is useless for regression detection: production fleet lost 30 percent of tensor-core utilization to a silent driver upgrade while gpu-util stayed in the high 80s — tensor pipe counter tracked the drop exactly — spheron postmortem — https://www.spheron.network/blog/we-lost-30-tensor-core-utilization-to-a-cuda-driver-update-a/
- Grade: A- (production postmortem)
- Bucket: measurement-methodology. The most dangerous monitoring illusion quantified in production: the dashboard metric everyone alerts on did not move during a 30% regression. GPU-Util measures kernel occupancy not work throughput. Fleet lesson: unheld driver packages drift through routine os updates — the regression was configuration drift, not a deploy. Driver version pinning and tensor-pipe counters are the operational controls.
