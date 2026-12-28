# Wave: entry 9839 (2026-12-26)

## 9839. Stochastic control analysis grounded in empirical iteration-time measurements of enterprise LLM serving: when prefill and decode phases share GPU resources, prefill tasks throttle the processing speed of concurrent decodes, creating state-dependent contention — service rates are a function of what else is running, not a property of the request — compounded by workload heterogeneity across applications with vastly different input and output lengths. Queueing models with fixed service rates misdescribe LLM serving structurally: the many-server analysis must use state-dependent service rates or its optimal allocations are optimal for a system that does not exist. Standard serving heuristics are outperformed by policies that regulate prefill admission explicitly. Capacity planning borrowed from fixed-rate queueing theory understates contention and overstates effective capacity at high load. https://arxiv.org/abs/2602.02987

- Grade: A-
- Bucket: measurement-validity
