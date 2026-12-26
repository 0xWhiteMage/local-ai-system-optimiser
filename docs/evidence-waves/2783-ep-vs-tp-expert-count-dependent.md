# Wave: entry 2783 (2026-12-26)

## 2783. expert parallelism achieves 85-102 percent of tensor parallel throughput depending on expert count: matches or exceeds tp for 60-64 expert models, naive hybrid underperforms both — measurement — https://doi.org/10.1109/sieds69358.2026.11540265

- Grade: B+ (peer-reviewed measurement)
- Bucket: serving-moe. The parallelism-mode answer for moe inverts with model architecture: expert count determines whether ep or tp wins, and mixing them naively loses to either pure mode. No universal moe serving layout — the correct parallelism is read off the model's expert count.
