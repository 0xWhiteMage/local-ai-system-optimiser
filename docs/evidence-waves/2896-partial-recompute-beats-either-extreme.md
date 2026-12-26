# Wave: entry 2896 (2026-12-26)

## 2896. optimal kv transfer: partially recomputing on the decode gpu while transferring the rest beats both full transfer and full recompute — the hybrid interior optimum — nika analysis — https://www.scitepress.org/Papers/2026/149209/149209.pdf

- Grade: B+ (analytical optimization)
- Bucket: networking. The interior optimum: neither transfer-everything nor recompute-everything is correct — the optimal split is interior and depends on the gpu speed ratio. Binary architectural choices usually hide continuous decisions: how much to transfer is a dial, not a mode. Serving architecture is a continuous optimization space discretized by convention.
