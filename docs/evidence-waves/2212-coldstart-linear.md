# Wave: entry 2212 (2026-12-25)

## 2212. cold start model loading is linear in model size with perfect correlation: loading weights dominates — delivery path determines the constant — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/29416b66c2149872b9d1415a3fd2c5e0-Paper-Conference.pdf
- Grade: A- (measurement breakdown)
- Bucket: serving-config. The cold-start cost structure: weight bytes divided by delivery bandwidth — predictably boring, which means loading optimization is purely an io-path problem. 140gb artifacts take thousands of seconds over provisioned cloud storage. Cold start is a capacity-planning input: scaling decisions must account for minutes-scale load times at large model sizes, and faster delivery paths pay off linearly.
