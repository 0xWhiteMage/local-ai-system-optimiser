# Wave: entry 9766 (2026-12-26)

## 9766. Cost audit of an open-source agent system on 960 MMLU-Pro questions with Claude, GPT, and Kimi models: an agent costs 1.3-2.9x the direct call to the same model without being detectably more accurate; consensus-of-three or review-by-another costs 3.5-4.5x with 95% intervals excluding gains above 1.9 points; a Claude reviewer lifting a Kimi agent to 87.7% reaches 87.3% without the Kimi reply at all — the scaffolding contributes cost, not content. Worse, of three to four model calls per request only one produces the reply and receives no text from the others; two of three configurations cannot use their chain-of-thought output and no error is reported; consensus reports success even when remaining members disagree. Multi-agent architectures need cost audits against the direct-call baseline and information-flow audits of what actually reaches the final prompt — complexity is not evidence of additive value. https://arxiv.org/abs/2612.40969

- Grade: A
- Bucket: measurement-validity
