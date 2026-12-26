# Wave: entry 5242 (2026-12-26)

## 5242. automatic context sizing that overcommits vram spills model layers to system ram dropping decode from 18 to 0.9 tokens per second making kv arithmetic errors catastrophic — upstream issue — https://github.com/ollama/ollama/issues/16020

- Grade: B+ (upstream documented, root caused)
- Bucket: kv-evidence. The overcommit cliff: kv cache sizing errors cause weight spilling making memory arithmetic errors 20x decode costs — validated.
