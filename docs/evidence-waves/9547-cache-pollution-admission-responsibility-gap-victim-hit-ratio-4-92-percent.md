# Wave: entry 9547 (2026-12-26)

## 9547. Multi-tenant prefix-cache measurement in vLLM: shared caching turns GPU memory into persistent cross-tenant state, so a tenant materializing new KV blocks can force others to lose reusable state — the admission-responsibility gap that request-time schedulers, object-value replacement, and static partitioning all fail to close; under one-touch pollution the victim cache hit ratio collapses to 4.92%, and metering newly materialized blocks with debt-carrying admission responsibility restores it to 84.87%. Multi-tenant cache sharing is a denial-of-service surface that hit-rate aggregates hide. https://arxiv.org/abs/2608.01657

- Grade: A
- Bucket: security-privacy
