# Wave: entry 9915 (2026-12-26)

## 9915. RSI-Scale production measurement on large clusters serving over 400,000 multi-turn agents: scheduling policies evolved online by the served model itself, applied as incremental live updates in 12-40 seconds with millisecond atomic switches and zero request errors, lift sustained throughput up to 1.91x under tight KV memory and up to 29.8 percent over the strongest baseline even without memory pressure. The calibration loop is the enabler: a fast agent-calibrated CPU cluster simulator predicts live throughput within 1.3 percent mean error at 45-200x the speed of the prior simulator at zero GPU cost, making iterative policy search practical where GPU trials consume thousands of GPU-hours. Static scheduling configurations forfeit the majority of achievable throughput when workloads evolve continuously — agentic data-synthesis pipelines shift faster than any fixed policy can track. Simulator fidelity, not algorithm sophistication, is the binding constraint on self-improving infrastructure. https://arxiv.org/abs/2612.40527

- Grade: B+
- Bucket: power-governance
