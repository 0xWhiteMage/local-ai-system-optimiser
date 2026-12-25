# Wave: entry 1765 (2026-12-25)

## 1765. ollama scheduler silently overflowed layers into host ram on multi-gpu partial offload: reported as gpu-offloaded but running from system memory with pcie overhead; spread flag byte-for-byte ineffective — issue analysis — https://github.com/ollama/ollama/issues/14351
- Grade: B+ (detailed reproduction report)
- Bucket: measurement-methodology. The silent-fallback pattern at the scheduler layer: layers reported offloaded were actually host-resident — the configuration flag did nothing measurable. Users cannot trust placement reports; verify memory locations independently. Another instance of the suspend/resume silent-cpu-fallback pattern: the system reports the intent, not the reality.
