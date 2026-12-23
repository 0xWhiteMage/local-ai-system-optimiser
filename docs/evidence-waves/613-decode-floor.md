# Wave: entries through 613 (2026-12-24)

613. decode memory-bound but NOT bandwidth-limited on fast GPUs (A- 44-cell cross-GPU): R_floor 0.7-0.8 on L4 but 0.21-0.31 on H100 — fixed overheads dominate on fast hardware; the bandwidth-roofline framing is correct on low-end and wrong on high-end. CUDA Graphs capture much of the gap
