# Wave: entry 5491 (2026-12-26)

## 5491. disaggregating attention from expert modules yields 2.56x per gpu decoding throughput because holistic deployment leaves experts memory bound at small batches making moe serving architecture the throughput lever — controlled measurement — https://arxiv.org/html/2504.02263v4

- Grade: A- (controlled measurement)
- Bucket: moe-evidence. The moe disaggregation win: experts need large batches to escape memory bound making module separation enable the batching — measured.
