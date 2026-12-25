# Wave: entry 1835 (2026-12-25)

## 1835. speculative decoding verification dominates execution at 42-95 percent while drafting cost is batch-dependent: draft-model overhead falls from 47 percent at batch 1 to 16 percent at batch 512 — execution anatomy — https://arxiv.org/abs/2601.11580
- Grade: A- (systematic measurement)
- Bucket: engine-compatibility. The speculative-decoding cost structure mapped: verification is the dominant cost and grows with batch, meaning speculation taxes exactly the regime serving needs most. ngram drafting costs nothing but verifies the same — the overhead inversion across mechanisms means speculation choice is a batch-regime decision. Confirms why spec decoding degrades at high concurrency: you pay verification compute for tokens you would have generated anyway.
