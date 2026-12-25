# Wave: entry 2055 (2026-12-25)

## 2055. disaggregation effectiveness is traffic-shape-dependent at scale: most effective for prefill-heavy patterns and larger models — dynamic rate matching required — hundreds of thousands of design points — https://proceedings.mlsys.org/paper_files/paper/2026/file/d49cee5f3a79d97d719df255689d83d7-Paper-Conference.pdf
- Grade: A (large-scale systematic study)
- Bucket: serving-config. The systematic version: across a massive design space, disaggregation's value is conditional on traffic shape, model size, and dynamic rate matching — not a universal serving upgrade. Even in serving architecture, the no-universal-configuration law holds. For single-node inference hosts this entire question is moot — reinforces that datacenter serving evidence rarely transfers to workstations.
