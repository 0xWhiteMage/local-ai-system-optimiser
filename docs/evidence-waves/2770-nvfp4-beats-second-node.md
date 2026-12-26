# Wave: entry 2770 (2026-12-26)

## 2770. nvfp4 reduces unloaded latency more than adding a second spark at bf16: precision beats hardware — one spark also uses less gpu energy per token at matched concurrency — gb10 cluster study complementary findings — https://arxiv.org/abs/2611.20289

- Grade: A- (peer-reviewed measurement, complementary findings)
- Bucket: gb10-cluster. The deployment arithmetic inverted: quantizing the model gains more latency than doubling the hardware — precision is a stronger lever than scale-out for single-user latency. And scale-out costs energy per token even when it wins speed. Replication beats tensor parallelism at high concurrency while tp wins low — the same hardware has three different correct answers depending on the concurrency target. Entry 2515's source with the deployment-guidance findings.
