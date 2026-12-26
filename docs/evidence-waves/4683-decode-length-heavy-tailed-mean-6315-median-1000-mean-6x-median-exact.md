# Wave: entry 4683 (2026-12-26)

## 4683. production decode lengths are heavy tailed with mean 6315 versus median 1000 tokens making the mean 6x the median so capacity planning on averages misprovisions for the tail-dominated reality — production trace — https://proceedings.mlr.press/v306/li26n.html

- Grade: B+ (production trace measurement)
- Bucket: serving. The decode length distribution: heavy tails make mean-based capacity planning systematically wrong because a small fraction of long generations consume most decode capacity — mean 6x median. tail-dominated. plan for tails.
