# Wave: entry 4731 (2026-12-26)

## 4731. partitioning database memory with respect to access patterns improves query performance by as much as 75 percent but requires knowledge available only inside the application making os-level numa policies structurally under-informed — measurement — https://btw-2013.de/proceedings/Experimental%20Evaluation%20of%20NUMA%20Effects%20on%20Database%20Management%20Systems.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The numa information asymmetry: access-aware placement wins 75% but needs application knowledge the kernel lacks making os numa tuning inherently inferior to application-level placement — 75% app-level only. kernel blind. read-only posture validated.
