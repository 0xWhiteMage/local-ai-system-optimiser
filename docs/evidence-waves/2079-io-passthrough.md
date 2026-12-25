# Wave: entry 2079 (2026-12-25)

## 2079. nvme char-interface io passthrough yields 16-40 percent higher iops than block path: upstreamed kernel mechanism — fast24 measurement — https://www.usenix.org/system/files/fast24-joshi.pdf
- Grade: A (peer-reviewed, upstreamed)
- Bucket: storage-io. The block-layer cost quantified: bypassing it is worth a fifth to two-fifths of io throughput. Relevant to model loading and kv-offload paths where io is the bottleneck. Kernel-version-dependent availability — the io performance landscape keeps shifting underneath static tuning advice.
