# Wave: entry 2119 (2026-12-25)

## 2119. prefix-cache thrashing is a stability cliff: above all-miss capacity hits cease entirely and median session latency multiplies 20.8-35.4x — admission control is the only fix — controlled study — https://simg.baai.ac.cn/paperfile/7edd9f19-18b4-4285-9a61-8cd1115d5dd8.pdf
- Grade: A (controlled measurement with queueing-model proof)
- Bucket: serving-config. The serving-overload failure mode formalized: caching does not degrade gracefully — it inverts. Above the stability threshold every cached entry evicts before reuse, so the cache becomes pure overhead while queues grow linearly. Spreading load over time doesn't help; only admission control does. Serving capacity planning must respect the all-miss rate as a hard stability boundary, not a soft target.
