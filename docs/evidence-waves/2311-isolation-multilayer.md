# Wave: entry 2311 (2026-12-25)

## 2311. cpu isolation requires multi-layer housekeeping offload: rcu callbacks, irq affinity, workqueues, timer ticks all must move — cpuset alone insufficient — rt tuning documentation — https://static.sched.com/hosted_files/eoss2023/1d/Linux%20Real-Time%20kernel%20and%20tuning%20robotics%20platform%20-%20Krzysztof%20Kozlowski%2C%20Linaro%20-%20ELCE%202023.pdf
- Grade: A- (vendor engineering documentation)
- Bucket: kernel-config. Why isolation tuning is out of scope for general-purpose tools: correct isolation requires coordinated changes across a dozen kernel mechanisms — partial isolation delivers partial benefit with full complexity. nohz_full carries its own context-switch penalty and must match workload shape. The isolation-benefit evidence is real but the configuration burden explains why it belongs to specialized deployments not general optimizers.
