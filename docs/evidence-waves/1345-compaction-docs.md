# Wave: entry 1345 (2026-12-24)

## 1345. kernel documentation admits compaction causes latency spikes in unsuspecting applications: compaction_proactiveness has non-trivial system-wide impact — upstream docs — https://kernel.org/doc/html/latest/admin-guide/sysctl/vm.html
- Grade: A (vendor/kernel-official documentation)
- Bucket: compaction. Kernel-official corroboration of the compaction tension: vm.compaction_proactiveness documentation warns compaction has non-trivial system-wide impact moving pages between processes and can cause latency spikes in unsuspecting applications; values above 80 trigger compaction more often and 100 causes excessive background activity. The upstream default of 20 is itself the compromise — corroborating both the KFD stall evidence and the doctor's read-only advisory stance.
