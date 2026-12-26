# Wave: entry 3249 (2026-12-26)

## 3249. hopper decode gemms report 72 percent sm utilization while filling only a fraction of fixed 64-row matrix fragments: the utilization number hides how much work is useful — measurement — https://arxiv.org/abs/2609.12923

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. The hardware-mechanism explanation for misleading utilization: tensor core fragment granularity means small-batch decode reads as busy while doing little real work. Gpu utilization is not comparable across batch sizes or phases — capacity planning on utilization percentages is structurally unsound. Requires fragment-aware metrics.
