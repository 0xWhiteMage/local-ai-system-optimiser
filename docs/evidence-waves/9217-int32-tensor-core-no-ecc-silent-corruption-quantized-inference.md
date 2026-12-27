# Wave: entry 9217 (2026-12-26)

## 9217. INT32 accumulators inside GPU tensor cores have neither parity nor ECC — a transient fault in the quantized inference datapath returns a valid but wrong integer and raises no interrupt; silent data corruption is architecturally unprotected in integer quantized inference, and unweighted checksums are blind by construction to errors that cancel on both axes. https://arxiv.org/abs/2609.19743

- Grade: A
- Bucket: correctness
