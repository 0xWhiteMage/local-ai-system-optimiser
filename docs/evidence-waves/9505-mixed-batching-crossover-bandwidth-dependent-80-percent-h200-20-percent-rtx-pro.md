# Wave: entry 9505 (2026-12-26)

## 9505. Controlled batching measurement: prefill-decode interference inflates mixed batching per-step marginal cost above pure decode, but the crossover depends on GPU memory bandwidth — on the 4.8 TB/s H200 interference dominates only when decode tokens exceed 80% of the batch, while on the 1.792 TB/s RTX PRO 6000 the threshold plummets to 20%; optimised exclusive batching achieves up to 41.9% higher throughput on bandwidth-constrained GPUs. The correct batching strategy is a bandwidth-dependent choice, so datacenter-tuned scheduling defaults are wrong for consumer hardware. https://arxiv.org/abs/2606.00516

- Grade: A
- Bucket: memory-hierarchy
