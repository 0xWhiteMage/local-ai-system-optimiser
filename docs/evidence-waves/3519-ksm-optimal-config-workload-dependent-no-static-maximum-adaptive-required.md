# Wave: entry 3519 (2026-12-26)

## 3519. workloads with different memory usage patterns require different ksm configuration parameters to achieve maximum savings: adaptive configuration is required because sharing opportunities and costs shift with workload — measurement — https://doi.org/10.1109/hipc.2013.6799096

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The ksm no-universal-config documented: scan aggressiveness trades cpu cost against sharing opportunity and both sides are workload-determined — page comparison and checksum consume the majority of cycles. Deduplication savings for write-heavy workloads can nullify through copy-on-write breaking. Another kernel memory knob with no static optimum.
