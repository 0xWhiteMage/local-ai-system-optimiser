# Wave: entry 3256 (2026-12-26)

## 3256. cross-os measurement: malloc returns null under memory exhaustion only on windows — every other os kills processes by heuristic, not necessarily the offender — measurement — https://arxiv.org/abs/2208.08484

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The allocation-failure illusion documented across six operating systems: applications cannot reliably handle memory exhaustion because allocation success is decoupled from memory availability. Explains why inference servers die mysteriously rather than failing gracefully: error handling for oom is structurally impossible on linux. Capacity planning must leave margin because software cannot defend itself.
