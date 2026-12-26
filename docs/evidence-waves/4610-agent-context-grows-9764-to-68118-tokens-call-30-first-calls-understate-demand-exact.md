# Wave: entry 4610 (2026-12-26)

## 4610. median agent session context grows from 9764 tokens on the first call to 41045 by call 11 and 68118 by call 30 making capacity estimates from early calls systematically understate kv demand — production measurement — https://arxiv.org/abs/2610.22863

- Grade: A- (production measurement, millions of calls)
- Bucket: serving. The agent memory growth quantified: context accumulates 7x across a session making static per-session capacity allocation wrong for agentic workloads — 7x growth. Early estimates wrong. Dynamic demand.
