# Wave: entry 2900 (2026-12-26)

## 2900. compaction_proactiveness kernel documentation: range 0-100 default 20, nonzero write triggers immediate compaction, zero disables — pages of different processes moved around can cause latency spikes in unsuspecting applications — vendor documentation — https://kernel.org/doc/html/latest/admin-guide/sysctl/vm.html

- Grade: A (kernel documentation)
- Bucket: linux-memory. The proactive compaction knob documented with its own warning: the kernel vendor states compaction causes latency spikes in unsuspecting applications — the cure has a cost documented in the prescription. Above 80 the system becomes more sensitive but compacts less per pass — the fragmentation-stability trade is dial-shaped, not binary. This is why compaction tuning stays ledger-only: the vendor documentation itself describes workload-dependent downside.
