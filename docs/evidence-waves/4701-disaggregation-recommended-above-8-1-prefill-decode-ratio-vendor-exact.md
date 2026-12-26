# Wave: entry 4701 (2026-12-26)

## 4701. disaggregated serving is recommended once the prefill to decode token ratio exceeds 8 to 1 with production workloads showing median ratios near 70 making architecture choice workload-ratio-determined — vendor guidance plus production trace — https://arxiv.org/abs/2607.02043

- Grade: B+ (vendor guidance, production trace)
- Bucket: serving. The disaggregation threshold quantified: the architecture pays off only when prefill dominates by nearly an order of magnitude making disaggregation correct for document workloads wrong for chat — threshold 8 to 1. ratio decides. workload-shaped.
