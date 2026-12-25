# Wave: entry 1885 (2026-12-25)

## 1885. mlx default memory limit sits above metal's recommendedMaxWorkingSetSize on every mac: framework defaults exceed the driver recommendation, and preparedBytes faults of 205-215gb appear in logs before resets — operator analysis — https://github.com/Augustas11/macprovider/pull/2263
- Grade: A- (operator measurement with kernel logs)
- Bucket: memory-management. The framework-versus-driver mismatch quantified: mlx defaults to min(1.5x working set, 0.95x ram) which exceeds what metal recommends on every machine — the framework's default is structurally unsafe. IOGPUCommandDescriptor prepare faults are the stress marker visible before resets. Cross-confirms 1884 from a second operator: apple inference memory limits must be set explicitly because every layer of default is wrong in the dangerous direction.
