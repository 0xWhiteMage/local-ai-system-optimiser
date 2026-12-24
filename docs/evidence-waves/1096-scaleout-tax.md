# Wave: entry 1096 (2026-12-24)

## 1096. passthrough gpu scale-out tax: 9 percent single-vm, 21.5 percent at 8 vms; interrupt and idle-domain mechanisms — IEEE GaaS study — https://ieeexplore.ieee.org/document/7056038
- Grade: A- (peer-reviewed empirical study with root-cause analysis)
- Bucket: virtualization. Pass-through GPUs degrade 9% under one VM and 21.5% under eight consolidated VMs; root causes identified as HLT-instruction idle-domain context switches (66.7% idle time), interrupt delivery scaling (frequency +127%), and LLC-miss compensation failure — consolidation density, not passthrough itself, drives the virtualization tax.
