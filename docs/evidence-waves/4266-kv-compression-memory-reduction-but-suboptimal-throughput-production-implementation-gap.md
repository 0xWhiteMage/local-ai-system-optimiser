# Wave: entry 4266 (2026-12-26)

## 4266. kv cache compression reduces memory but current implementations do not optimize for production serving resulting in suboptimal throughput: compression algorithms and serving engines are not co-designed — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/26289c647c6828e862e271ca3c490486-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement, MLSys)
- Bucket: serving. The compression implementation gap documented: kv compression saves memory but loses throughput in production engines making compression benefit theoretical not practical — compression is not free. Memory saved throughput lost. Implementation is the gap.
