# Wave: entry 4746 (2026-12-26)

## 4746. across 155410 production gpus online inference jobs run at median sm utilization of only 6 percent with genai inference consuming 94 percent of gpu memory but only 5 percent of sm compute — production measurement — https://www.usenix.org/system/files/osdi26-li-suyi.pdf

- Grade: A+ (production fleet measurement, OSDI, 155k GPUs)
- Bucket: gpu. The fleet-scale decode verdict final: at hyperscale genai inference is 94% memory and 5% compute making memory the only binding constraint and compute utilization structurally irrelevant — 6% sm median. memory-exhausted. definitive.
