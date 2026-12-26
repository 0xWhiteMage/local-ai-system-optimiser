# Wave: entry 4370 (2026-12-26)

## 4370. pytorch caching allocator achieves only 58-89 percent memory utilization with reserved memory exceeding active peak by up to 42 percent: allocator overhead is the largest single gpu memory waste — measurement — https://arxiv.org/html/2607.11136

- Grade: A- (controlled measurement)
- Bucket: serving. The allocator waste quantified: framework memory management wastes up to half of gpu memory making allocator behavior a first-order capacity factor — reservation inflates. Active is half. Framework tax.
