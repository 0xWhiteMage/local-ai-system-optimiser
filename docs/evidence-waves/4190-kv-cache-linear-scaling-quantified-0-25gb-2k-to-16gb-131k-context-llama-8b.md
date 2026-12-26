# Wave: entry 4190 (2026-12-26)

## 4190. kv cache memory scales linearly from 0.25 gb at 2k context to 16 gb at 131k context for llama 8b consuming 100 percent of an 8gb gpu at 65k: context capacity is arithmetic — measurement — https://kth.diva-portal.org/smash/get/diva2:2109971/FULLTEXT01.pdf

- Grade: A- (controlled measurement)
- Bucket: serving. The kv linear scaling quantified exactly: cache memory doubles with context length making long-context serving capacity a simple arithmetic calculation — context memory is linear. 8gb gpu dies at 65k. Capacity is arithmetic.
