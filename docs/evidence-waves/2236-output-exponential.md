# Wave: entry 2236 (2026-12-25)

## 2236. output lengths fit exponential distributions at population level: memoryless — remaining length unconditioned on length so far — production analysis of billions of requests — https://arxiv.org/html/2505.09999v3
- Grade: A- (production trace analysis)
- Bucket: serving-config. The population-level shape confirmed across huge production volume: memoryless in aggregate while heavy-tailed per-prompt — both true at different levels of analysis. Practical reading: progress gives no information about remaining length (memoryless), but some prompts are intrinsically long-output (per-prompt variance). The learnable-length-ranks evidence operates on the per-prompt component; the memoryless component caps how much scheduling can exploit it.
