# Wave: entry 9631 (2026-12-26)

## 9631. Serving-system measurement on vLLM at 85% load: measuring each token deadline from the last emitted token discards the slack a request accumulates when earlier iterations run fast, and filling the budget exactly leaves no room for mispredictions — cumulative deadlines that bank slack fund larger prefill chunks, raising goodput 19.9% over per-token deadlines and TTFT attainment from 69.6% to 82.7%. Latency-target scheduling quality depends on the deadline accounting convention, not just the scheduler; per-token reset semantics systematically undersize feasible work. https://arxiv.org/abs/2612.10091

- Grade: B+
- Bucket: measurement-validity
