# Wave: entry 1645 (2026-12-24)

## 1645. gb10 decode memory traffic measured directly: mistral 7b reads 13.47 gib per token — weights plus kv — at 83 percent of nvidia's specified bandwidth, via l2 sector counters — cupti measurement study — https://arxiv.org/html/2611.29915
- Grade: A (novel measurement methodology on target hardware)
- Bucket: gb10-measurement. The first direct byte-level measurement of GB10 decode memory traffic: Mistral 7B decode moves 13.47 GiB per token and sustains 83% of specified bandwidth — GB10 decode is much closer to bandwidth-saturated than discrete-GPU batch-1 (27-31% in the 44-cell study), because unified memory eliminates the transfer overheads. Also methodologically crucial: GPU memory traffic is measurable on GB10 only through L2 sector counters — the SMMU counts translations, not bytes. Direct evidence for the project's exact hardware.
