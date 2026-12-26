# Wave: entry 3522 (2026-12-26)

## 3522. on gb10 clusters tensor parallelism accelerates decoding up to 2.5x over rdma — the reverse of the usual datacenter trade-off — because single-node decode is memory-bandwidth bound and tp divides the per-node weight read — measurement — https://csdl-downloads.ieeecomputer.org/proceedings/sc-w/2026/1221/00/122100a167.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: gb10-cluster. The edge-cluster tp inversion documented: link bandwidth is not the bottleneck with decode traffic under 4 percent of the 200gbps link even at batch 32 yet communication latency changes token latency 2-7x — the constraint is latency not bandwidth. On memory-bound hardware tp parallelizes the scarce resource making distribution profitable where datacenter gpus make it costly.
