# Wave: entry 1629 (2026-12-24)

## 1629. kv cache offloading wears ssds from years to months: production write volumes exceed drive capacity repeatedly, and attention-type-aware admission extends lifetime 7.3x — gandalf measurement — https://arxiv.org/html/2610.30791
- Grade: A- (systematic measurement)
- Bucket: serving-memory. SSD offload has a hardware-lifetime cost invisible to performance metrics: production KV write volumes shorten SSD life from years to months. Attention-type-aware admission extends lifetime 7.3x at negligible hit-rate cost. Operators adopting SSD KV offload are making a consumable-hardware decision, not just a capacity decision — write endurance belongs in the offload cost model.
