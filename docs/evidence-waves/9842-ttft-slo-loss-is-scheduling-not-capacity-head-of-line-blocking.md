# Wave: entry 9842 (2026-12-26)

## 9842. Caesura measurement on a 400B-class model on two B300 GPUs with production traffic: during bursts, stock serving engines lose most TTFT SLO attainment to head-of-line blocking — both at admission and within chunked prefill — and control-theoretic prefill scheduling meets a 3-second TTFT SLO for 1.7-4.2x more requests than the best tested SGLang scheduler, raising attainment to 97.1% on L-Eval and 88.5% on Mooncake with no additional hardware. Tail-latency failure under burst load is predominantly a scheduling artifact: capacity that appears insufficient is actually mis-sequenced, and the fix is algorithmic not capital. SLO-attainment comparisons across serving systems measure scheduler quality more than engine throughput — a slow system with good admission control beats a fast system without it. Buying more GPUs to fix TTFT treats a queueing problem as a capacity problem. https://arxiv.org/abs/2612.30744

- Grade: A-
- Bucket: measurement-validity
