# Wave: entry 2663 (2026-12-25)

## 2663. memory available versus pressure stall approaches to oom prevention: fedora adopted earlyoom, psi based tools use pressure information — lwn analysis — https://lwn.net/Articles/829567/
- Grade: B+ (analysis)
- Bucket: memory-management. The two prevention philosophies documented: polling available memory versus pressure stall triggers. Both are userspace compensations for kernel behavior. Process level memory management is a poor fit for the problem — cgroup level management is architecturally right. Validates the cgroup memory detection emphasis.
