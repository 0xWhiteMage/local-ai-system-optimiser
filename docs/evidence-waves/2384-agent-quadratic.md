# Wave: entry 2384 (2026-12-25)

## 2384. agent input cost grows quadratically in steps: cumulative input i0 t plus beta t(t-1)/2 — extra steps not linearly priced, retries doubly expensive — production measurement — https://aclanthology.org/2026.realm-1.24.pdf
- Grade: A- (production measurement)
- Bucket: serving-config. The agentic cost structure quantified: each step re-pays the accumulated context, so total cost is quadratic in episode length. 76.6 percent of input tokens are fixed prefix re-paid every step. Agent efficiency is dominated by history management, not step execution. Context bounding matters more the longer agents run — a capacity-planning input for agentic self-hosting.
