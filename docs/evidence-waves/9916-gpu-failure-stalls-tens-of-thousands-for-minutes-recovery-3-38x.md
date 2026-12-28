# Wave: entry 9916 (2026-12-26)

## 9916. FlashFix large-scale training recovery measurement across six vision and language models: even with checkpointing and restart optimisations, each failure leaves tens of thousands of GPUs stalled for minutes. Hot-standby failover with SmartNIC-mirrored gradient replicas off the critical path recovers in 0.4-14.1 seconds — 3.2-38x faster than existing systems at under 4 percent failure-free overhead — exploiting the REVERSIBILITY of optimizers like Adam to undo interrupted steps and restore consistency without checkpoint restoration or job restart. Failure cost at fleet scale is dominated by the recovery-gap stall, not the failure itself: minutes of idle time across tens of thousands of GPUs per failure exceeds the cost of continuous replication. Standby capacity operators already provision can be converted into near-zero recovery time without additional hardware. The restart-restart-restart paradigm forfeits one to two orders of magnitude of fleet utilization relative to failover design. https://arxiv.org/abs/2612.24905

- Grade: A-
- Bucket: correctness-validation
