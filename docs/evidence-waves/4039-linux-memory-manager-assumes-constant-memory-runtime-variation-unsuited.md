# Wave: entry 4039 (2026-12-26)

## 4039. linux memory manager design assumes constant physical memory making runtime memory variation poorly supported: memory capacity changes violate core design assumptions — measurement — https://hdl.handle.net/10919/31608

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The constant-memory assumption documented: the kernels memory manager architecture presumes fixed capacity meaning hotplug ballooning and dynamic resizing fight the design — memory elasticity is not native. Memory capacity is presumed static. Dynamic memory environments stress design assumptions.
