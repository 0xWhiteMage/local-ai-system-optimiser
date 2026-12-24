# Wave: entry 1350 (2026-12-24)

## 1350. pd disaggregation starves prefill capacity under some traffic: unified aggregation recovers 43-49 percent goodput — goodput-optimized serving — https://arxiv.org/html/2508.01989
- Grade: A- (controlled comparative measurement)
- Bucket: disaggregation. The disaggregation penalty measured from the other side: pure PD-disaggregation lacks prefill-processing capacity under decode-heavy phases, and a unified design that lets decode-heavy instances supplement prefill recovers 43-49% goodput. Static disaggregation ratios mismatch drifting traffic — the right prefill:decode resource split is time-varying, not architectural.
