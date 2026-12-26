# Wave: entry 4485 (2026-12-26)

## 4485. layer offloading penalizes decode far more than prefill with just three layers offloaded cutting decode throughput by roughly a third and near-total offloading incurring 84-88 percent penalty — measurement — https://kth.diva-portal.org/smash/get/diva2:2109971/FULLTEXT01.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The offload decode cost documented: even minimal gpu-to-cpu offloading destroys decode throughput making offload a capacity extension not a performance strategy — offload kills decode. Third lost at 3 layers. Last resort only.
