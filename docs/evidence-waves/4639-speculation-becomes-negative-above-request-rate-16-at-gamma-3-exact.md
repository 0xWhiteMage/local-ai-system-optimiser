# Wave: entry 4639 (2026-12-26)

## 4639. proposing 3 speculative tokens causes performance degradation above 16 requests per second and proposing 5 tokens becomes useless above 12 rps making speculation benefit load-dependent and harmful at serving rates — measurement — https://arxiv.org/pdf/2406.14066v2

- Grade: B+ (controlled measurement)
- Bucket: serving. The speculation inversion point quantified: speculation costs compute at high concurrency turning negative exactly where serving operates making it contraindicated for multi-tenant — negative above 16 rps. Load-dependent. Serving harmful.
