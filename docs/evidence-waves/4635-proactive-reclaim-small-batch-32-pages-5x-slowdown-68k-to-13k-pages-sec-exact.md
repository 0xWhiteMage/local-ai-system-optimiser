# Wave: entry 4635 (2026-12-26)

## 4635. limiting proactive reclaim batches to 32 pages caused 5x reclaim throughput regression from 68047 to 13742 pages per second because of reclaim start-stop cycle overhead requiring decaying batch sizes — upstream kernel commit — https://lkml.iu.edu/hypermail/linux/kernel/2402.0/03086.html

- Grade: A (upstream kernel commit)
- Bucket: linux-memory. The reclaim batching cost exact: small batches multiply fixed per-cycle overhead making reclaim efficiency batch-size-dependent — 32-page batches 5x slower. Start-stop overhead. Kernel fixed.
