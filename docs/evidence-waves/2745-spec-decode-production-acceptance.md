# Wave: entry 2745 (2026-12-26)

## 2745. speculative decoding production acceptance measured over 29 hours: 66 percent of draft tokens accepted across 17k requests — acceptance varies by workload type 54 reasoning versus 71 synthetic — production counters — https://avelin.ai/lab/speculative-decoding-draft-acceptance-in-production

- Grade: A- (production measurement at scale)
- Bucket: serving-architecture. The production acceptance baseline: mtp-style drafting accepted two of three draft tokens across 17k real requests — but acceptance is workload-shaped, reasoning content 54 percent versus synthetic 71, so the speedup differs per traffic mix. Mean prompt 130k tokens with mean reply 792 — the production shape where speculation pays is long-prompt agentic work. Acceptance length is the missing metric in most speculation benchmarks: without it the ceiling is unknown, exactly as the two-spark operator found.
