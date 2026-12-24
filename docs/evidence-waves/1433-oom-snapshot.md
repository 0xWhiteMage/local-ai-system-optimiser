# Wave: entry 1433 (2026-12-24)

## 1433. the oom victim is a pressure snapshot not causal history: the allocating task often differs from both the cause and the victim — incident analysis — https://danielcosenza.com/posts/lx-oom-killer/
- Grade: B+ (kernel behavior analysis)
- Bucket: oom. OOM forensics clarified: the killed process is whoever scores highest at the pressure moment — not the process that caused the exhaustion nor necessarily the one allocating. Victim tables are snapshots, not causal history. Debugging OOMs requires memory-growth timelines, not kill logs — corroborating why the memory watchdog watches MemAvailable trends rather than reacting to kills.
