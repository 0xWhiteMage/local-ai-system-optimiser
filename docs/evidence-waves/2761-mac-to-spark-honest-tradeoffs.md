# Wave: entry 2761 (2026-12-26)

## 2761. mac studio replaced by two gx10 cluster with honest negative accounting: idle power a few watts versus 100w combined 24-7 — memory bandwidth halves per node — what got worse documented — operator experience — https://www.himstedt.org/blog/from-mac-studio-to-dgx-spark-cluster/

- Grade: C+ (operator experience, honest negatives)
- Bucket: platforms. Rare honest migration account: the scaling decision explicitly counts what was lost — idle power multiplied by an order of magnitude and per-node bandwidth halved — against what was gained. Dense-model decode got worse; the models that mattered justified it anyway. Hardware selection is workload-mix selection: the correct platform is whichever bottleneck your models hit first, and the answer inverts per user.
