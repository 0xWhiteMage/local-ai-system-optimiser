# Wave: entry 3646 (2026-12-26)

## 3646. peak goodput spans 0.9 to 19.9 requests per second across six serving engines on identical hardware driven almost entirely by batching policy and kv cache efficiency while per-token latency varies only 2.5x — measurement — https://www.ijisae.org/index.php/IJISAE/article/download/8406/7391/14037

- Grade: B+ (controlled measurement)
- Bucket: serving. The engine-choice magnitude quantified honestly: the spread is scheduling-and-memory not kernel speed — capacity is a software property. Paged kv management halves memory footprint 38 versus 71gb for identical service. Ttft-under-load is the dominant lever and it is scheduling not compute.
