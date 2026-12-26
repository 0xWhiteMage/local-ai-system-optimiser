# Wave: entry 4412 (2026-12-26)

## 4412. swappiness is structurally bypassed on mglru because even swappiness 200 cannot force anonymous reclaim when the oldest anonymous generation is empty: the generation distribution determines outcome not the knob — kernel analysis — https://acm-stag.literatumonline.com/doi/10.1145/3828523.3857058

- Grade: A (kernel mechanism analysis, SIGOPS production)
- Bucket: linux-memory. The swappiness bypass mechanism documented: the canonical memory balancing knob is void on modern kernels because generation structure overrides scan weights — swappiness is void. Knob disconnected. Mechanism final.
