# Wave: entry 5209 (2026-12-26)

## 5209. balancing tokens per gpu degrades memory bound moe serving because it increases activated experts making the standard load balancing objective counterproductive — measurement — https://arxiv.org/html/2512.09277v1

- Grade: A- (controlled measurement, 8xA100)
- Bucket: serving-evidence. The moe balancing inversion: token count balancing inflates expert activation making memory not compute the balance target — validated. counterintuitive negative.
