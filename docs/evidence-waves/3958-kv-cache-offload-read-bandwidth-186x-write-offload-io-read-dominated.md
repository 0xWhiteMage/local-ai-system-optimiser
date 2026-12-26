# Wave: entry 3958 (2026-12-26)

## 3958. kv cache offload io is overwhelmingly read-dominated — read bandwidth 186x write because cache is written once but read many times: offload performance is read-bandwidth-bound — measurement — https://doi.org/10.1145/3719330.3721230

- Grade: A- (controlled measurement)
- Bucket: serving. The kv offload io shape characterized: storage provisioning for kv offload should optimize read paths since writes amortize — symmetric storage assumptions misdesign the tier. Offload economics are read-dominated. Cache tier design is asymmetric-io engineering.
