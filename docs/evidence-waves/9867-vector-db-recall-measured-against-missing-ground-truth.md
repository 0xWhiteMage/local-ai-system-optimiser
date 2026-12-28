# Wave: entry 9867 (2026-12-26)

## 9867. Supernova vector-database benchmark analysis: existing VDB benchmarks lack filtered, sparse, or multi-vector retrieval coverage, payloads and metadata, and ground-truth results for recall evaluation — meaning published recall numbers are often computed against approximate or absent references, measuring agreement-with-another-approximation rather than correctness. Exact ground truth is far cheaper than the field assumes: 120,000 dense, sparse, and filtered queries over 10 billion vectors computed exactly in 41.6 minutes on 20 EC2 instances for 32.41 dollars. The recall-evaluation crisis in vector search is a laziness artifact, not a cost constraint — exact references at 10-billion scale cost less than a single benchmark run of the systems being evaluated. Recall claims against approximate ground truth are circular: approximate search evaluated by approximate search can converge on shared error. https://arxiv.org/abs/2612.37646

- Grade: A-
- Bucket: measurement-validity
