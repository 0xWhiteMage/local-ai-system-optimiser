# Wave: entry 3014 (2026-12-26)

## 3014. the kernel oom killer is invoked only when allocation actually fails — too late and too deep within the kernel to make good decisions — and a single free page can reset the scan counter looping forever — kernel documentation — https://lwn.net/Articles/932680/

- Grade: A (kernel documentation)
- Bucket: linux-memory. The kernel-oom structural failures documented: victim selection happens at the worst moment with the least information, the trigger can be postponed indefinitely by a trickle, and juicy-target heuristics hit the wrong process. Userspace oom killers acting on pressure signals exist precisely because the kernel mechanism is structurally insufficient. Validates psi-based detection and headroom posture over reliance on the kernel oom.
