# Wave: entry 1855 (2026-12-25)

## 1855. perfopt measured at only plus 2.9-3.8 percent prefill on strix halo in interleaved-boot testing — contradicting the 18-23 percent headline — with the security trade-off documented: gpu memory accesses no longer iommu-checked — independent measurement — https://github.com/hyukudan/strix-halo-usb4-driver/blob/main/docs/PERFOPT.md
- Grade: A- (controlled interleaved-boot measurement, contradicts headlines)
- Bucket: driver-version. MEASURED CORRECTION: the independent operator measurement on the exact target hardware shows single-digit prefill improvement, not the widely-quoted 18-23% (which appears concentrated in lower-end hardware). The honest security framing documented: perfopt removes iommu checking of gpu memory accesses specifically while keeping translation for everything else — a narrower tradeoff than amd_iommu=off but a real one. Gain magnitude is hardware-tier-dependent, so the benefit claim needs qualification.
