# Wave: entry 4752 (2026-12-26)

## 4752. sarathi analysis shows even 5x prefill overhead is acceptable when decode improves 2x because decode dominates total time making prefill efficiency the wrong optimization target in mixed serving — measurement — https://arxiv.org/html/2308.16369

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The optimization inversion: because decode is 90% of serving time sacrificing prefill efficiency for decode continuity is net-positive making intuitive prefill tuning counterproductive — inversion confirmed. phase-weighted. counterintuitive.
