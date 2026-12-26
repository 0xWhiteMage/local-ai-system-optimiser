# Wave: entry 3191 (2026-12-26)

## 3191. across 155,410 production gpus idle capacity is stranded by node mismatch cpu imbalance and network locality constraints — not fractional fragmentation, which is now negligible — fleet measurement — https://www.usenix.org/system/files/osdi26-li-suyi.pdf

- Grade: A (peer-reviewed fleet measurement)
- Bucket: serving. The utilization-waste mechanism at hyperscale: allocation constraints strand whole gpus even under high demand — capacity fragmentation is topological, not fractional. Explains why utilization metrics overstate availability: free capacity that cannot be allocated is not capacity. Cluster efficiency is a placement problem, not a sharing problem, in modern gpu fleets.
