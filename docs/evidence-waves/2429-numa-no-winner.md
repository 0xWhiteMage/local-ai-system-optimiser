# Wave: entry 2429 (2026-12-25)

## 2429. numa placement policies have no universal winner across memory intensive workloads: first touch default evaluated against interleave localalloc preferred — workload determines optimum — systematic evaluation — https://www.cs.unb.ca/~sray/papers/ICDE2020_NUMA_Main_Memory_Query.pdf
- Grade: A- (systematic evaluation)
- Bucket: numa. The placement-policy landscape: consolidation risks interconnect congestion; spreading risks remote access — the optimum is workload-shaped. Even where numa tuning helps, which policy helps is not fixed. Confirms the project posture of diagnostic-only numa guidance: automation would need workload classification that doesn't exist.
