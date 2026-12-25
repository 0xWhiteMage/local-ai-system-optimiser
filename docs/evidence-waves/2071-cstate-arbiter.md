# Wave: entry 2071 (2026-12-25)

## 2071. adaptive c-state arbitration halves response time at low load while saving power versus both default and disabled states — controlled measurement — https://skanev.org/papers/cal16carb.pdf
- Grade: A- (controlled measurement)
- Bucket: cpu-power. The both-ways-win proof that the c-state tradeoff is arbitrable: dynamic management beat both extremes. But the mechanism is os-internal, not user-tunable — the actionable content for inference hosts is awareness that interactive latency includes wake cost, and the deep-idle-costs-cold-microarchitecture evidence. Not a tuning target; a measurement framing.
