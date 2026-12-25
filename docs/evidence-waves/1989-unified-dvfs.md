# Wave: entry 1989 (2026-12-25)

## 1989. unified cpu-gpu energy-aware scheduling cuts ttft and tpot 37.1 percent versus governor-only control on mobile inference — frequency pinning combinations beat autonomous control — mlsys measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/136b9a13861308c8948cd308ccd02658-Paper-Conference.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: frequency-power. The governor-is-not-enough evidence from the mobile side: coordinating cpu and gpu frequencies jointly beats independent governor control substantially, and many fixed frequency combinations dominate autonomous control on both latency and energy simultaneously. Supports the cpugov-experimental premise that frequency control matters for inference, while confirming the choice is joint-workload-dependent — strengthening the case for experimental rather than recommended tier.
