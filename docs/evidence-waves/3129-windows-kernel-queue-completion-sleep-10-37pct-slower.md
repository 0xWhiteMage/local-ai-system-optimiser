# Wave: entry 3129 (2026-12-26)

## 3129. windows decode runs 10-37 percent slower than linux on identical strix halo hardware because kernel-mode queues force completion sleeps: gpu idle gaps of 1.0-1.3s per 400 tokens versus 0.2-0.3s — mechanism-measured — https://github.com/ROCm/hrx-system/issues/3396

- Grade: B+ (mechanism-measured controlled comparison)
- Bucket: amd-hardware. The os-performance mechanism nailed: windows wddm forces every completion through event waits, injecting microsecond idle gaps between every kernel — and the idle time additionally drops the memory clock, compounding 1.2-1.25x. Explains the windows penalty mechanistically: it is synchronization architecture, not driver quality. Validates linux-first deployment for inference on amd.
