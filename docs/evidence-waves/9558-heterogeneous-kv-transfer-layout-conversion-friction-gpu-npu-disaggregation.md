# Wave: entry 9558 (2026-12-26)

## 9558. Heterogeneous-serving systems analysis: disaggregating prefill to GPUs and decode to NPUs is motivated by complementary efficiency, but the KV transfer joining the phases is complicated not just by bandwidth — the devices differ in inter-device communication mechanisms AND in KV cache tensor layouts, so layout conversion becomes a first-order cost on the critical handoff path; heterogeneous-phase designs cannot be evaluated from each device peak efficiency because the transfer layer introduces conversion costs with no homogeneous analogue. https://arxiv.org/abs/2610.29873

- Grade: B+
- Bucket: measurement-validity
