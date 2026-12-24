# Wave: entry 1611 (2026-12-24)

## 1611. benchmark depth flatters strix halo by 26-42 percent: shallow prefill-decode tests measure 19.48 versus 14.39 tokens per second at real 65k context depth — measurement methodology evidence — https://github.com/dinesh-se/strix-halo-llm-stack
- Grade: B (single-system measured)
- Bucket: measurement. Context depth is a benchmark validity variable: the same box measures 26% faster decode and 42% faster prefill at shallow depth than at realistic 65k-token context. Published tok/s numbers without stated depth are systematically optimistic — KV-cache pressure grows with depth and memory-bandwidth-bound decode degrades as the working set grows.
