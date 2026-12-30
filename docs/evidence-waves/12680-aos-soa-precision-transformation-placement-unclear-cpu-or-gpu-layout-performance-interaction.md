# Wave: entry 12680 (2026-12-26)

## 12680. Layout-precision evidence: AoS vs SoA layout interacts with reduced-precision conversion placement — it remains unclear whether conversions should execute on CPU or GPU when compute runs on accelerator. LAYOUT-PRECISION INTERACTION: MEMORY CROWN — echoing the soa evidence converging with 12567/12658: data layout and precision decisions interact with placement; optimization dimensions aren't independent — memory doctrine gains layout evidence. Platform-dependent outcome: mechanism — echoing the platdep evidence converging with 12268/12480: transformation benefits vary across GPU platforms; measurement per platform is required — measurement-validity gains platform evidence. Bandwidth-motivation validation: doctrine — echoing the bandmot evidence converging with 12215/12679: reduced precision addresses bandwidth constraints; memory pressure drives precision choices — memory doctrine gains precision evidence. Directly relevant: memory doctrine — consumer performance optimization requires joint layout-precision-placement decisions — memory doctrine sharpens. https://arxiv.org/abs/2512.05516

- Grade: B+
- Bucket: memory-hierarchy
