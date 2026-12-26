# Wave: entry 3553 (2026-12-26)

## 3553. single-threaded numa workloads never degrade more than 20 percent even with all memory remote: the remote-access penalty is bounded while congestion effects in multithreaded operation dominate — measurement — https://cacm.acm.org/practice/challenges-of-memory-management-on-modern-n-uma-systems/

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The remote-access penalty bounded: distance costs at most a fifth of performance in isolation — the larger numa effects come from controller and interconnect congestion under concurrency not wire delay. Placement optimization should target congestion avoidance not distance minimization. Replicates the congestion-not-distance finding with clean isolation.
