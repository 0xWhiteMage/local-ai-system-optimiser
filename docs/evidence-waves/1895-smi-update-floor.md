# Wave: entry 1895 (2026-12-25)

## 1895. nvidia-smi power readings update at 10-50hz while gpu activity runs at ghz: majority of power dynamics invisible to instantaneous sampling — sensor study — https://arxiv.org/html/2312.02741
- Grade: A- (controlled square-wave benchmark)
- Bucket: measurement-methodology. The power-update frequency floor quantified: v100 updates every 20ms, a100 every 101ms regardless of query rate — the sensor itself is the bottleneck. Short-lived power events are invisible to nvidia-smi entirely. Inference power claims based on instantaneous readings alias the true waveform; only integrated energy over long windows is trustworthy, reinforcing 1893.
