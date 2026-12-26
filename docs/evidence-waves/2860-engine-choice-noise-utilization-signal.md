# Wave: entry 2860 (2026-12-26)

## 2860. three engines within 2.8 percent of each other on identical a40 hardware while moving from concurrency 1 to 64 cuts cost 41x: engine choice is noise compared to utilization — controlled comparison — https://www.compareaicost.com/research/vllm-vs-sglang-vs-tensorrt-llm-a40

- Grade: B+ (controlled comparison)
- Bucket: serving. The deployment-economic finding: engine selection is a few-percent decision while utilization is a 40x decision — the entire engine-comparison genre optimizes the small variable. Cost per token is dominated by how full the gpu runs, not which software runs it. Benchmarking effort should measure utilization levers before engine deltas.
