# Wave: entry 1696 (2026-12-24)

## 1696. preemption benefit in llm serving is memory-pressure-dependent: reduces latency up to 2.3x under tight kv memory but increases it up to 1.5x when memory is ample — dbms-inspired scheduling study — https://arxiv.org/html/2411.07447v4
- Grade: A- (systematic simulation + real-system validation)
- Bucket: serving-scheduling. Even serving-layer preemption follows the no-universal-rule pattern: the same policy helps or harms purely as a function of memory pressure. Tight memory inverts the sign of scheduling advice — capacity and policy are coupled, so neither can be evaluated alone.
