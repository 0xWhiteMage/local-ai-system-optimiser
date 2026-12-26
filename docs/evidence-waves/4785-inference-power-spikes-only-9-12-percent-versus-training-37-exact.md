# Wave: entry 4785 (2026-12-26)

## 4785. production llm inference power spikes only 9-11.8 percent in 2-40 second windows versus 37.5 percent for training because inference draw is diurnal and flatter making power provisioning less tight — production measurement — https://foci.uw.edu/papers/asplos24-llmpower.pdf

- Grade: A (production cluster measurement, Microsoft)
- Bucket: gpu. The inference power profile: flat diurnal inference demand means power infrastructure sees milder transients than training making oversubscription safer for inference clusters — 3-4x smaller spikes. production-measured. provisioning-relevant.
