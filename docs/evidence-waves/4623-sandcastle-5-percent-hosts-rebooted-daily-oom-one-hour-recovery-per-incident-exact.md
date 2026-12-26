# Wave: entry 4623 (2026-12-26)

## 4623. about 5 percent of sandcastle build hosts rebooted unexpectedly every day with each kernel oom kill requiring nearly an hour before the host was up again because partial kills left jobs in undefined states — production case study — https://facebookincubator.github.io/oomd/docs/oomd-casestudy.html

- Grade: A (production case study, Meta/Facebook)
- Bucket: linux-memory. The oom production cost exact: kernel kills of single processes within multi-process jobs corrupt job state requiring full cancellation and hour-long recovery — 5 percent daily reboots. 1 hour recovery. cgroup-scoped kills required.
