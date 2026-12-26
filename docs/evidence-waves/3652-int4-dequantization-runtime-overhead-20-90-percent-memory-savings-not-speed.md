# Wave: entry 3652 (2026-12-26)

## 3652. existing int4 quantization suffers 20-90 percent runtime overhead from dequantizing weights or partial sums: memory savings fail to convert to speed without algorithm-system co-design — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/fbe2b2f74a2ece8070d8fb073717bda6-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: quantization. The dequantization-tax quantified: reading fewer bytes does not mean running faster when every read requires expansion — the speedup requires kernels that keep compute in low precision. Explains why naive quantization sometimes slows inference. Memory reduction and speed are separate objectives requiring separate mechanisms.
