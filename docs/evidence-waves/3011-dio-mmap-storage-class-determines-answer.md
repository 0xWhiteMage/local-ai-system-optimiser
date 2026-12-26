# Wave: entry 3011 (2026-12-26)

## 3011. direct io model loading fastest cold on all five nvme systems tested at 16-76 percent but mmap 29x faster warm on network storage: correct load mode is storage-class-determined — cross-system measurement — https://github.com/ggml-org/llama.cpp/discussions/34032

- Grade: B+ (cross-system measurement)
- Bucket: storage. The load-mode answer flips across storage classes: dio wins cold on fast nvme, loses catastrophically warm on network storage where caching is the point. Even the direction of the correct choice is hardware-determined — no universal load configuration exists. Validates detection-and-advice over mutation for io paths: the system can measure storage class but not the cold-warm usage mix.
