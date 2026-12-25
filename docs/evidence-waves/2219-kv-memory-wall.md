# Wave: entry 2219 (2026-12-25)

## 2219. kv cache is the new memory wall: one 128k-token sequence adds 42gb for llama-3-70b, one million tokens needs 328gb — linear scaling no architecture escapes — analysis — https://arxiv.org/abs/2609.30854
- Grade: A- (analysis with workload arithmetic)
- Bucket: serving-config. The capacity-planning arithmetic formalized: kv cache dwarfs weights at long context — mqa gqa mla compress the constant, never the scaling law. Context-length offerings are memory-capacity commitments: a 128k-context service on 70b-class models budgets 42gb per concurrent sequence. Long-context marketing and serving economics diverge by orders of magnitude.
