# Wave: entry 3556 (2026-12-26)

## 3556. cgroup memory accounting uses first-touch attribution so a restarted container does not account for pages already in memory: the oom killer never fires for the real consumer and the host becomes unreachable — production incident — https://www.usenix.org/system/files/srecon21_slides_ahammed.pdf

- Grade: B+ (production incident analysis)
- Bucket: linux-memory. The accounting-attribution failure documented operationally: shared and cached pages belong to whoever touched them first not whoever uses them — container restart resets accountability while memory persists. Memory limits enforced on wrong numbers protect nothing. Validates the memory-metric distrust findings with a production casualty.
