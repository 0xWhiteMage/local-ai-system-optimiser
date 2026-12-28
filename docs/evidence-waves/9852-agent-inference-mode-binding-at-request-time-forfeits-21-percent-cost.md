# Wave: entry 9852 (2026-12-26)

## 9852. CONDUCTOR per-inference mode scheduling analysis: batch APIs price at approximately half the real-time streaming rate, yet existing agent interfaces bind each request to one mode before execution — the runtime cannot revise the decision as conditions change. An SLO-optimized dynamic scheduler meets every simulated deadline at approximately 21% lower cost than all-immediate execution. The cost of an agent inference is a runtime decision, not an API selection: workload latency tolerance varies within a single agent trajectory, so static mode binding either pays real-time prices for deferrable work or misses deadlines on urgent steps. Agent cost optimization is a scheduling problem invisible to interfaces designed around one mode per request — the cost-attainment frontier is only reachable when the mode abstraction is lifted out of the client API. https://arxiv.org/abs/2612.27277

- Grade: A-
- Bucket: power-governance
