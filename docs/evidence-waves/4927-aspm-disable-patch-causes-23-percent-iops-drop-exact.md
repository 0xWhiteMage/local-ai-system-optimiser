# Wave: entry 4927 (2026-12-26)

## 4927. a kernel commit disabling aspm during napi poll caused 23 percent iops regression in nvme-over-fabrics workloads making pcie power management interaction with io performance unpredictable — upstream report — http://lists.infradead.org/pipermail/linux-nvme/2023-July/041139.html

- Grade: A- (upstream kernel regression report)
- Bucket: linux-io. The aspm interaction chaos: pcie power state changes have non-local performance effects across network and storage making aspm tuning genuinely unpredictable — prohibition validated. cross-device effects.
