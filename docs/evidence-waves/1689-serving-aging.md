# Wave: entry 1689 (2026-12-24)

## 1689. llm serving engines leak slowly in production: 36-hour measurements show statistically significant memory growth in all deployments — tens of kb per hour even in the cleanest engine — software aging study — https://arxiv.org/abs/2606.11916
- Grade: A- (controlled longitudinal measurement)
- Bucket: serving-reliability. Software aging is real but slow in modern serving engines: every deployment configuration showed significant linear memory growth over 36 hours, private pages not shared mappings. The practical consequence: long-running inference servers need periodic restart or memory headroom for growth — capacity planning that assumes static footprint is wrong over days. Client metrics stay stable while memory accumulates: aging is invisible until it is not.
