# Wave: entry 4067 (2026-12-26)

## 4067. vllm pre-allocates gpu memory for the full context window maintaining constant memory footprint regardless of actual batch size: serving memory cost is configuration-determined not load-determined — measurement — https://arxiv.org/abs/2604.05012

- Grade: B+ (controlled measurement)
- Bucket: serving. The memory footprint independence documented: gpu memory consumption is fixed by configuration not by load meaning memory pressure in serving is self-inflicted through capacity settings — inference memory cost is a planning decision not a load consequence. Serving memory is pre-committed. Utilization doesn't drive memory use.
