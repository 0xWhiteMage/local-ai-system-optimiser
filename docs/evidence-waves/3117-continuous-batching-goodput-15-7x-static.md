# Wave: entry 3117 (2026-12-26)

## 3117. continuous batching sustains up to 15.7x the goodput of static batching at equal latency slos: scheduling is the largest controllable serving variable — benchmark measurement — https://www.ijisae.org/index.php/IJISAE/article/download/8406/7391/14037

- Grade: B+ (controlled benchmark measurement)
- Bucket: serving. The scheduling lever quantified at scale: iteration-level scheduling versus batch-level is worth more than most hardware differences — the engine policy layer dominates capacity. Explains the ollama-vllm measured gaps: they are scheduling-policy gaps more than runtime-quality gaps. Serving capacity is software-defined to a first approximation.
