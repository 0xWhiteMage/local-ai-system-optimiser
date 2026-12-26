# Wave: entry 2802 (2026-12-26)

## 2802. bpf_proactive_reclaim kfunc: reclaim target per call capped and policy-controlled, memory.high-style batching — ebpf memory policy entering mainline — kernel development — https://lwn.net/Articles/1095508/

- Grade: A- (kernel development documentation)
- Bucket: linux-memory. Mainline is converting memory management from fixed heuristics to programmable policy: the kfunc design explicitly leaves when-and-how-hard to bpf programs rather than kernel constants. The direction validates the ledger's core finding — there is no universal memory configuration, so the kernel is making the policy layer loadable. Future tuning targets will be policies, not values.
