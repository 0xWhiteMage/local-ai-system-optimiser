# Wave: entry 2796 (2026-12-26)

## 2796. nvidia official playbook for connecting two dgx sparks: rocev2 gpudirect runtime configuration with staged validation — perftest gdr capability must be verified before gpu-memory rdma tests — vendor documentation — https://build.nvidia.com/playbooks/connect-two-stations/instructions

- Grade: A (vendor documentation)
- Bucket: gb10-cluster. The vendor-validated cluster setup path: gdr validation is gated on perftest capability flags and acs/data-direct checks — the staged ordering reflects how many independent pieces must align before gpu-memory rdma works. Cluster setup failures are mostly capability-detection failures, not configuration errors: validate each layer before testing the next.
