# Wave: entry 9957 (2026-12-26)

## 9957. Production travel-agent experience report inside a large online travel platform: of 308 merged behavioral fixes, 80 percent changed only code and 2 percent only instruction text — rising to 91 percent code-only in the latest month. The architecture rule: the language model works out what the traveler means and writes the reply, but code decides everything that must be right — currency, totals, filters, positions, saves — from typed data, never by matching the traveler words. Production behavior control migrates to code over time: prompt-level fixes are rare and decreasing because instruction-text changes cannot carry correctness obligations. Simulated-traveler evaluation found the judge model raised 223 findings of which only 121 confirmed real — even production judge precision is barely half, so automated monitoring findings need human confirmation. Deterministic-by-design layering is the empirically stable architecture for deployed conversational agents. https://arxiv.org/abs/2612.40356

- Grade: A
- Bucket: correctness-validation
