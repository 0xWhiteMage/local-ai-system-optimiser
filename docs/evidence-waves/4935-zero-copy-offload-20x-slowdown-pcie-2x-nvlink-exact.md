# Wave: entry 4935 (2026-12-26)

## 4935. zero-copy kv offload incurs over 20x slowdown on pcie and 2x on nvlink-c2c because repeated fetching exposes the interconnect bandwidth gap making direct-access offload unviable for compute-intensive reuse — measurement — https://www.usenix.org/system/files/osdi26-luo.pdf

- Grade: A+ (peer-reviewed measurement, OSDI)
- Bucket: serving-evidence. The zero-copy wall exact: direct cpu-memory access by gpu costs 20x on pcie making offload require caching or prefetch not direct access — interconnect-bound. offload design constraint.
