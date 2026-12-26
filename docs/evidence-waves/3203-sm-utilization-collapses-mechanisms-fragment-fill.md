# Wave: entry 3203 (2026-12-26)

## 3203. sm utilization collapses distinct mechanisms into one misleading number: fixed 64-row matrix fragments mean small-batch decode fills only a fraction of each fragment with real rows — counter-validated analysis — https://arxiv.org/html/2609.12923

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement-methodology. The utilization-metric decomposition completed: the counter is correct but narrow — an elapsed-cycle pipeline proxy that cannot distinguish useful work from fragment waste. Explains the gpu-util-flat-during-regression finding mechanistically: utilization can look identical while useful throughput diverges. Capacity decisions require the eight-view breakdown, not the scalar.
