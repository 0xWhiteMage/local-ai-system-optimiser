# Wave: entry 2258 (2026-12-25)

## 2258. chunked prefill works because prefill saturates compute at a few hundred tokens: chunking overhead minimal with gqa — mechanism analysis — https://doi.org/10.1145/3759441.3759444
- Grade: A (peer-reviewed)
- Bucket: serving-config. Why chunking is nearly free: prefill is compute-saturated early so subdivision loses little, and gqa reduces the repeated-kv-read cost that made chunking expensive for mha models. Architectural shifts change tuning answers — chunked prefill's value grew as models adopted gqa. Another example of configuration optima moving with model architecture.
