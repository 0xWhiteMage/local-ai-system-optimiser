# Wave: entry 2800 (2026-12-26)

## 2800. vllm vendor documentation: speculative decoding method selection depends on model family traffic pattern hardware and sampling — eagle mtp draft ngram each win in different operating points — vendor documentation — https://docs.vllm.ai/en/latest/features/speculative_decoding/

- Grade: A (vendor documentation)
- Bucket: serving. The vendor concedes the matrix: no speculative method wins universally — the correct choice is a function of qps, model family, and hardware, exactly the workload-dependent shape. Vendor docs now encode what the ledger measured: adaptive methods that size verification per request beat fixed ones under fluctuating load. Configuration is operating-point selection, not optimization.
