# Wave: entry 4827 (2026-12-26)

## 4827. over tcp-class links tp8 decode speedup is only 2.50x versus 2.61x at tp4 meaning higher parallelism actively hurts when interconnect is slow making the scaling curve non-monotone — measurement — https://arxiv.org/abs/2611.02975

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The parallelism inversion exact: beyond the interconnect-supported degree adding gpus decreases throughput making more parallelism worse on commodity networks — inverted scaling. non-monotone. measured.
