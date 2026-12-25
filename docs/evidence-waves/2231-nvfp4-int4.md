# Wave: entry 2231 (2026-12-25)

## 2231. nvfp4 and int4 quality nearly identical on average: degradation entirely attributable to fp4 casting error not scale factors — int4 higher variance — controlled comparison — https://arxiv.org/html/2509.23202v3
- Grade: A- (controlled comparison)
- Bucket: quantization. The fp4 format question answered: accuracy loss comes from the 4-bit value representation itself, not the scaling machinery — microscaling doesn't recover accuracy because there's nothing to recover. Nvfp4's real advantage is speed not quality (matches byte-ratio gains measured on gb10). Choosing nvfp4 for quality reasons is empirically wrong; choosing it for the memory-bandwidth dividend is right.
