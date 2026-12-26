# Wave: entry 5508 (2026-12-26)

## 5508. gb10 kernel optimization improves prefill 28-31 percent but leaves decode completely unchanged because decode is memory bandwidth bound making kernel work unable to touch generation speed — controlled measurement — https://github.com/swesty/gb10-kernel-lab

- Grade: B+ (controlled measurement)
- Bucket: gb10. HIGH VALUE the kernel optimization boundary: decode is immune to kernel optimization on gb10 because bandwidth dominated making memory the only decode lever — measured. confirms decode memory bound verdict at optimization boundary.
