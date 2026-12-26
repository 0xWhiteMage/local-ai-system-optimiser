# Wave: entry 2729 (2026-12-26)

## 2729. nccl cost model exact on most contexts and badly wrong in a few: protocol selection errors concentrated in specific message-size and topology combinations — online bandit correction — measurement — https://arxiv.org/abs/2611.11303

- Grade: A- (peer-reviewed measurement)
- Bucket: networking. The protocol-selection failure shape mapped: nccl's static cost model is mostly right but badly wrong in concentrated regions — exactly the decode message sizes documented in entry 1932 on gb10 clusters. The tuner-plugin corrective exists upstream. Operator takeaway: unexplained cluster decode slowness at specific sizes is a known artifact class with a correction path, not hardware.
