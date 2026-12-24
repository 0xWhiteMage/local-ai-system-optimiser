# Wave: entry 1641 (2026-12-24)

## 1641. batch-1 decode achieves only 27-31 percent of the bandwidth floor on datacenter gpus: memory-bound but not bandwidth-limited across a 44-cell cross-gpu study — physical ai inference gap — https://arxiv.org/html/2605.30571
- Grade: A (systematic cross-hardware study)
- Bucket: inference-mechanics. The decode bandwidth gap is quantified properly: theoretical floor time versus observed step time shows H100/A100 batch-1 decode running at barely a third of what bandwidth physics allows. Memory-bound does not mean bandwidth-saturated — kernel overheads, launch latency, and memory-system inefficiency eat the rest. Validates the ledger's 88%-idle tensor core finding from the other direction: the ceiling is structural, not tuning.
