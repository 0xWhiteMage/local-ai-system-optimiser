# Wave: entry 4878 (2026-12-26)

## 4878. dirty throttling pauses write syscalls and even reads that must evict dirty pages with these stalls invisible to iostat and every standard counter making writeback stalls undetectable without ebpf — measurement — https://arxiv.org/abs/2609.12597

- Grade: B+ (controlled measurement)
- Bucket: linux-io. The observability hole: writeback stalls are invisible to standard monitoring making io performance diagnosis blind without kernel probes — invisible. ebpf required. monitoring gap.
