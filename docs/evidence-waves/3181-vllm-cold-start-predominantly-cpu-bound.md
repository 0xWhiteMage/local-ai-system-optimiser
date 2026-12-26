# Wave: entry 3181 (2026-12-26)

## 3181. vllm startup latency is predominantly cpu-bound across six startup steps: model loading is not the dominant cost — systematic characterization — https://proceedings.mlsys.org/paper_files/paper/2026/file/29416b66c2149872b9d1415a3fd2c5e0-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The startup-cost attribution surprise: initialization compilation and memory planning dominate over weight transfer — cpu speed affects cold start as much as storage speed. Refines the autoscaling-lookahead finding: the 2-10 minute replica startup is mostly cpu work, meaning faster storage alone cannot fix scaling lag. Cpu provisioning is a serving-availability variable.
