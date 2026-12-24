# Wave: entry 1356 (2026-12-24)

## 1356. window attention without sinks fails catastrophically: perplexity spikes the moment initial tokens leave the cache — the 22x speedup requires sink retention — streamingllm measurements — https://proceedings.iclr.cc/paper_files/paper/2024/file/5e5fd18f863cbe6d8ae392a93fd271c9-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: attention-sinks. The streaming-inference tradeoff quantified: pure sliding-window attention fails the moment the cache overflows (perplexity spikes irreversibly), but retaining just four initial sink tokens alongside the window restores stability — enabling 22.2x speedup. The cost of correct streaming is tiny (a handful of positions); the cost of incorrect eviction is total.
