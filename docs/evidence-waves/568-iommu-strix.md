# Wave: entries through 568 (2026-12-24)

568. amd_iommu off-vs-passthrough on Strix Halo (B+ controlled repeated suite): off beats pt consistently — tg +2-3% but pp +5-12% scaling with batch; ROCm/HSA queue traffic pays real cost even in passthrough. Platform-specific and phase-specific; the trade-off is now measured on both sides (gain here, total sleep-loss documented earlier) — the prohibition on IOMMU weakening stays intact
