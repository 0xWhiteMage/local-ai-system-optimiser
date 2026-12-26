# Wave: entry 3016 (2026-12-26)

## 3016. kernel developers agreed oom should invoke during thrashing even when not strictly out of memory because the system is already lost — reclaim feedback determines invocation — kernel summit documentation — https://lwn.net/Articles/684945/

- Grade: A (kernel summit documentation)
- Bucket: linux-memory. The thrash-detection principle endorsed upstream: waiting for strict memory exhaustion means the system dies of thrashing before the oom killer ever fires — the failure mode is livelock not exhaustion. Validates the psi-detection integration: pressure signals detect the lost-system state that memory counts cannot. Death-by-thrashing is the dominant real-world memory failure mode.
