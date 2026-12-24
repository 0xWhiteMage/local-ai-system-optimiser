# Wave: entry 1203 (2026-12-24)

## 1203. edge inference governors need memory-clock state: 150-200 frequency transitions per direction measured — arxiv governor study — https://arxiv.org/html/2606.16106v3
- Grade: B+ (cycle-counted probe measurements, controlled frequency transitions)
- Bucket: frequency-scaling. Edge DVFS characterization for inference: memory-clock state materially changes optimal CPU/GPU frequency decisions — governors lacking memory-clock awareness misjudge the coupled bottleneck. Frequency transitions themselves are slow enough (150-200 measured per direction in the probe design) that bursty decode outruns the governor.
