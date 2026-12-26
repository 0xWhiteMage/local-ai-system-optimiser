# Wave: entry 3380 (2026-12-26)

## 3380. batched ane prefill dispatch achieves 11.3x speedup over sequential proving the hardware matches gpu-class throughput — but only via private api while public coreml routes to gpu — measurement — https://atomgradient.github.io/hybrid-ane-mlx-bench/paper.pdf

- Grade: B+ (controlled measurement)
- Bucket: apple-silicon. The ane capability-access gap documented: the hardware can do 268 tok/s batched but apple ships no public path to reach it — coreml compute_units all silently uses gpu instead. Offloading prefill to genuine ane cuts gpu power draw 282x. The apple neural engine inference story is an api-access story not a hardware story.
