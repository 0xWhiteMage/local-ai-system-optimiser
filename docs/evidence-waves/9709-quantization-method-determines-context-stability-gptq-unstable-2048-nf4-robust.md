# Wave: entry 9709 (2026-12-26)

## 9709. Empirical evaluation on consumer-grade Turing hardware: at the same 4-bit width, GPTQ delivers superior throughput (51.6 tok/s) but exhibits significant context instability at 2048+ tokens, while NF4 maintains robust long-context performance — quantization METHOD, not bit-width, determines long-context stability, so throughput comparisons at short context select methods that fail at deployment context lengths. Quantization validation must measure at the longest intended context, because the stability failure is invisible at benchmark lengths. https://arxiv.org/abs/2611.14924

- Grade: A-
- Bucket: quantization-compression
