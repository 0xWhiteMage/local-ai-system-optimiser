# Wave: entry 1672 (2026-12-24)

## 1672. sub-linear memory attention methods fail multi-turn scenarios specifically: kv cache lifecycle evaluation shows sparse methods robust only where reuse patterns match — scbench analysis — https://proceedings.iclr.cc/paper_files/paper/2025/file/a540b17fb2295c736d5afd6c507acf66-Paper-Conference.pdf
- Grade: A (peer-reviewed ICLR benchmark)
- Bucket: serving-memory. KV cache method evaluation must cover the full cache lifecycle — generation, compression, retrieval, loading — because single-request evaluation misses the multi-turn failure modes entirely. Sub-O(n) methods break exactly in the conversational-reuse scenarios production serving depends on. Benchmark scope determines which methods look viable: lifecycle-blind evaluation is systematically optimistic.
