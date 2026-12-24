# Wave: entry 1099 (2026-12-24)

## 1099. perplexity-preserving kv compression is not behavior-preserving: aggressive mixed-precision saves 21 percent memory but loses 2.81 gsm8k points — KV caching study — https://doi.org/10.32388/rgd04f
- Grade: A- (native llama.cpp implementation, paired confidence intervals, occupancy-verified RULER)
- Bucket: kv-compression. Mixed-precision KV caching ablation: Q3 keys cost ~20% perplexity, Q2 catastrophic; conservative Q4K-Q3V statistically indistinguishable from Q4K-Q4V while saving 13.9%; aggressive Q4K-MixV saves 21% memory and even lowers perplexity yet loses 2.81 GSM8K points (paired 95% CI [-5.53,-0.08]) — likelihood and behavior diverge, so KV compression must be judged on tasks, not perplexity.
