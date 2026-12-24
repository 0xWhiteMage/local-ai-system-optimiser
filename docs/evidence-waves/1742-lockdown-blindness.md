# Wave: entry 1742 (2026-12-24)

## 1742. kernel lockdown confidentiality mode breaks ebpf production observability: bpf_probe_read disabled, perf cannot open kernel events — fedora reversed the default after the threat model was challenged — redhat bugzilla — https://bugzilla.redhat.com/show_bug.cgi?id=1815571
- Grade: B+ (vendor security-tracker record)
- Bucket: measurement-methodology. Security posture silently determines observability: lockdown mode disables the exact interfaces performance tooling needs, and distributions shipped it by default before the cost was understood. Measurement capability is a boot-configuration property — a machine can be unmeasurable by policy without any visible error, only absent data. When benchmarks or profiling silently produce nothing, check the security posture before blaming the tools.
