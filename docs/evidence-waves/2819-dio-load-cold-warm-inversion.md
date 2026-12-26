# Wave: entry 2819 (2026-12-26)

## 2819. direct io model loading fastest cold on all five nvme systems 16-76 percent but warm default mmap wins up to 29x on network storage: the correct load mode inverts with cache state and storage speed — six-system measurement — https://github.com/ggml-org/llama.cpp/discussions/34032

- Grade: A- (controlled cross-system measurement)
- Bucket: storage-io. The loading-mode answer measured across six systems: dio wins cold loads on fast nvme, mmap wins warm loads everywhere, and the crossover depends on storage speed — no universal default exists even for one engine. The production-versus-developer split matters: production sees mostly cold loads, developers mostly warm. Engine defaults embed assumptions about which user you are.
