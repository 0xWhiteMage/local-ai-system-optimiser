# Wave: entry 4941 (2026-12-26)

## 4941. vllm default spinning on its inter-process message queue pins three to four performance cores at 100 percent pushing gb10 soc to 96c while gpu sits at 70 making the cpu heat engine-caused busy-polling — measurement — https://artifacts.nacyot.com/dgx-spark-node-setup-en/

- Grade: B+ (controlled measurement, GB10 production setup)
- Bucket: gb10. The cpu heat root cause: vllm busy-polling not inference work causes the thermal load making cpu frequency capping a mitigation of engine behavior — engine-owned cause. host mitigation works.
