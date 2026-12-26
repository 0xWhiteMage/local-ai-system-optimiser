# Wave: entry 3953 (2026-12-26)

## 3953. sparse memory bandwidth utilization must account for activated parameters per layer not total model size because batch token routing determines actual memory traffic: dense-model bandwidth arithmetic is wrong for moe — measurement — https://arxiv.org/html/2412.07067v6

- Grade: A- (controlled measurement)
- Bucket: serving. The moe bandwidth accounting correction: batch composition changes which experts are read making memory traffic routing-dependent — two batches of identical size can have very different memory cost. Decode bandwidth models need routing-aware accounting. Moe serving capacity is batch-composition-dependent.
