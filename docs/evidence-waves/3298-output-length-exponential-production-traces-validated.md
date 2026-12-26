# Wave: entry 3298 (2026-12-26)

## 3298. output lengths follow exponential distributions remarkably well across production traces while input lengths are pareto-lognormal: decode length is memoryless — measurement — https://www.usenix.org/system/files/nsdi26-xiang-servegen.pdf

- Grade: A (production trace analysis)
- Bucket: serving. The decode-length memorylessness validated at billion-request scale: each token terminates with roughly constant probability independent of history — predicting output length from progress is structurally impossible. Scheduling predictions must come from prompt content not generation state. Confirms the variance-floor evidence with production-scale mechanism support.
