# Wave: entry 9214 (2026-12-26)

## 9214. Fixed-width KV quantization is limited to 2^b levels — the number of levels shrinks exponentially with bit width, causing severe information loss and rapid performance degradation at low bits; fixed width also fails to exploit the highly non-uniform KV distribution even after rotation and normalization — quantization representation limits are mechanism-exact. https://arxiv.org/abs/2609.19880

- Grade: A-
- Bucket: quantization
