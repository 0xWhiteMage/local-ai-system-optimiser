# Wave: entry 1307 (2026-12-24)

## 1307. decode arithmetic intensity clusters near 4 flop per byte on every gpu generation — memory-bound universally; prefill at 200-800 — roofline characterization — https://sc26.supercomputing.org/proceedings/posters/poster_files/rpost249s2-file3.pdf
- Grade: B+ (measured-ceiling rooflines on three hardware generations)
- Bucket: roofline. Measured-roofline inference characterization: decode clusters near 4 FLOP/byte on Jetson Thor, A100 and H200 alike — memory-bound independent of generation — while prefill spans 200-800 FLOP/byte, crossing into compute-bound on datacenter GPUs but not edge parts. Additional compute alone never fixes decode: only a higher memory roof does.
