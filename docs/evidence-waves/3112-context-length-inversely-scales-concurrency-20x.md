# Wave: entry 3112 (2026-12-26)

## 3112. kv cache growth makes concurrency inversely proportional to context length: 50k context serves 1 user versus 20 at 4k on identical hardware — theoretical and measured analysis — https://arxiv.org/abs/2405.08944

- Grade: A- (peer-reviewed analysis)
- Bucket: serving. The capacity-context inversion formalized: long context is not just slower per request — it divides total serving capacity directly. The concurrency budget is bytes-bounded, so doubling context halves concurrent users. Explains why long-context serving economics differ qualitatively: it is a different capacity regime, not a marginal cost. Context policy is capacity policy.
