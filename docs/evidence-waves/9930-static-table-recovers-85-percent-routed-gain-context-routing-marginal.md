# Wave: entry 9930 (2026-12-26)

## 9930. Router extraction-and-replacement experiment discarding trained model weights: a static per-token-type lookup table extracted from a trained router recovers 85 percent of the router reduction in validation loss over dense GPT-2 at comparable compute — most of the benefit of context-dependent routing is a reusable pattern of parameter sharing, not per-token contextual choice. Exchanging rows among tokens of equal width and similar frequency drops recovery to 60 percent and raises loss in all eight paired comparisons, so the pattern matters rather than the usage rates — each group runs almost as often yet loss rises. Dynamic routing infrastructure — the complexity, the load balancing, the expert parallelism — buys perhaps 15 percent of what the routing architecture appears to deliver. Serving-cost models of MoE overstate the value of the dynamic component; static allocation captures most of the gain at none of the runtime cost. https://arxiv.org/abs/2612.39962

- Grade: A
- Bucket: speculation
