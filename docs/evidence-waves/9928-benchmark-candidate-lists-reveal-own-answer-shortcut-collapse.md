# Wave: entry 9928 (2026-12-26)

## 9928. Audit of the Temporal Graph Benchmark shipped test files: candidate lists draw up to half their negatives from the past destinations of the source, so for sources with long history every list holds the same number of historical negatives — and a positive the source visited before adds one more, REVEALING THE ANSWER in the list composition itself. The leak is confirmed on every query of four shipped test files. A list-aware ranker trained on TGB-style lists learns their composition as a shortcut, and on lists that hide it its mean reciprocal rank on affected queries collapses; historical training negatives give simple rankers an offset that the benchmark lists reward and uniform lists penalize, and subtracting log sampling probability removes it only in part. Benchmark construction determines what models learn: ranking evaluations with structured negatives measure shortcut exploitation, not temporal reasoning, and the direction of the bias depends on the interaction between training and evaluation samplers. https://arxiv.org/abs/2612.40226

- Grade: A
- Bucket: measurement-validity
