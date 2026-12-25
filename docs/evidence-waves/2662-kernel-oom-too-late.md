# Wave: entry 2662 (2026-12-25)

## 2662. kernel oom killer fires too late in practice: systems freeze or livelock before automatic invocation, drops all disk cache first — userspace oom killers exist because of the gap — operational analysis — https://github.com/haklaf/nohang
- Grade: B+ (operational analysis)
- Bucket: memory-management. The oom timing evidence: kernel memory exhaustion handling is a last resort that fires after the damage — freezes precede kills. Userspace proactive killers (earlyoom, nohang, oomd) exist precisely because the kernel mechanism is too late for interactive use. Validates the memory pressure early warning posture — proactive memory management beats reactive killing.
