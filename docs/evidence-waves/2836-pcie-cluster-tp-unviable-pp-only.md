# Wave: entry 2836 (2026-12-26)

## 2836. consumer gpu pcie clusters: tensor parallelism unsuitable without nvlink due to synchronization delays, pipeline parallelism the only viable strategy despite bubbles — measured comparison versus monolithic — https://doi.org/10.21122/2309-4923-2026-1-54-59

- Grade: B+ (controlled measurement)
- Bucket: networking. The consumer-cluster verdict measured: pcie bandwidth versus nvlink is a 10x gap that kills tensor parallelism outright — pipeline is the only parallelism that tolerates slow interconnect. Consumer multi-gpu economics work for memory-critical tasks only because pp tolerates the fabric — the parallelism decision is made by the interconnect, not the model.
