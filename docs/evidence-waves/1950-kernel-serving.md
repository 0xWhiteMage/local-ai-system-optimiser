# Wave: entry 1950 (2026-12-25)

## 1950. kernel-owned networking for gpu serving measured: moving the request loop into ebpf/io_uring on stock linux viable for small-model serving — bpf-gpu-server measurement — https://eunomia.dev/_content-assets/docs/papers/bpf-gpu-server.pdf
- Grade: B+ (controlled measurement, 3.4m requests)
- Bucket: network. The userspace-overhead frontier: the python/clone-side serving overhead evidence (1945, 1918) extends into the network path — the request loop itself is measurable cost. Kernel-mediated serving reduces it but trades the flexibility the ecosystem depends on. Directional evidence that serving overhead is layered through every part of the stack, not concentrated in one place.
