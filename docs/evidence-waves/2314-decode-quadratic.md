# Wave: entry 2314 (2026-12-25)

## 2314. decode time has a quadratic term in output length: c times l plus b times lin times lout plus d times lout squared — ultra-long responses cost superlinearly — closed-form measurement — https://arxiv.org/html/2611.37527
- Grade: A- (systematic measurement with closed form)
- Bucket: serving-config. The long-generation cost structure quantified: each step re-reads the growing kv cache, so total decode time is quadratic in output length. Long-form generation isn't just more tokens — each token gets progressively more expensive. Capacity and pricing models that assume flat per-token cost are wrong for long outputs, increasingly so as outputs lengthen.
