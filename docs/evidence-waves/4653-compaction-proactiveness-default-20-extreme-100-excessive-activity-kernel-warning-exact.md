# Wave: entry 4653 (2026-12-26)

## 4653. linux proactive compaction defaults to 20 with the kernel documentation warning that extreme values like 100 cause excessive background activity and latency spikes in unsuspecting applications — vendor documentation — https://kernel.org/doc/html/latest/admin-guide/sysctl/vm.html

- Grade: A (vendor documentation)
- Bucket: linux-memory. The compaction knob bounded: the kernel itself documents compaction as system-wide latency-spike-inducing page movement making aggressive proactive compaction a regression source — default 20. 100 harmful. vendor-bounded.
