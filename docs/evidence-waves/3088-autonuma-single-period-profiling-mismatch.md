# Wave: entry 3088 (2026-12-26)

## 3088. autonuma applies one page-unmapping frequency per process while access patterns vary across pages: unstable workloads incur escalating fault storms — kernel analysis — https://doi.org/10.1109/access.2021.3069991

- Grade: A- (peer-reviewed kernel analysis)
- Bucket: linux-memory. The profiling-overhead mechanism documented: numa-hinting faults are induced page faults — os noise by design — and their frequency adapts inversely to workload stability, taxing exactly the workloads most sensitive to jitter. Explains autonuma variance across applications: the mechanism hurts where memory behavior is least uniform. Inference decode with streaming kv access is precisely the unstable-access shape.
