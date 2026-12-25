# Wave: entry 1841 (2026-12-25)

## 1841. cuda device memory is invisible to linux memory accounting on gb10: documented freezes where the oom killer never fired, sshd never completed banner, icmp still answered — 130 gib kv overcommit demand — dgx spark incident analysis — https://doi.org/10.5281/zenodo.24239250
- Grade: A (documented production incident with timeline)
- Bucket: memory-management. THE freeze mechanism on target hardware confirmed with full forensic timelines: unified memory consumed by cuda does not appear in the accounting the oom killer uses, so the machine hard-freezes with no killer invocation, no process stopped, network partially alive. Hung tasks cascade through unrelated subsystems (wifi, journal threads). This is the strongest evidence yet for capacity planning being the ONLY protection on gb10 — the kernel cannot save you because it cannot see the memory.
