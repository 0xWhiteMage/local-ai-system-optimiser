# Wave: entry 9403 (2026-12-26)

## 9403. Mobile MoE structural mismatch: NPU graphs are fixed at compile time but MoE expert selection happens at runtime, and one request touches most experts — more than a phone can hold in memory; dense models dominate mobile not because they are better but because their regular computation maps to fixed NPU graphs, so mobile MoE requires expert virtualization through flash-backed arenas rather than NPU-native execution. https://arxiv.org/abs/2609.06551

- Grade: A-
- Bucket: memory-hierarchy
