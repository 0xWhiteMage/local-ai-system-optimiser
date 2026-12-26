# Wave: entry 4898 (2026-12-26)

## 4898. ane decode achieves only 17 tokens per second versus 61 for mlx on m2 ultra making the neural engine a prefill-only device for llm inference — measurement — https://atomgradient.github.io/hybird-batch-prefill-on-ane/paper.pdf

- Grade: B (systematic measurement, 10-run averages)
- Bucket: apple-silicon. The ane decode inadequacy: neural engine decode is 3.5x slower than gpu making heterogeneous decode splitting pointless — prefill-only. decode gpu-bound. measured.
