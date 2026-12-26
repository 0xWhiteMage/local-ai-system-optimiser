# Wave: entry 4996 (2026-12-26)

## 4996. draft-mtp ngram-map speculation doubles decode throughput from 23.8 to 47.6 tokens per second on rx 7900 xtx with qwen3.8-27b at 128k context making speculation the largest single-user decode lever — measurement — https://github.com/szafranski/rx7900xtx-qwen3.8-27b-tuning/

- Grade: C+ (independent measurement, 30-minute soak)
- Bucket: amd-linux. The speculation single-user win replicated: speculation doubles decode at batch-1 long-context on amd making it the dominant interactive optimization — 2x. engine-owned. validated.
