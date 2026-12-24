# Wave: entry 1729 (2026-12-24)

## 1729. irq handling policy shapes both throughput and tail latency: irq suppression and kernel polling hold low tail latency to higher throughput than vanilla or irq packing — sigmetrics measurement — https://cs.uwaterloo.ca/~mkarsten/papers/sigmetrics2024-preprint.pdf
- Grade: A- (peer-reviewed controlled measurement)
- Bucket: networking. The interrupt-moderation findings refined: different IRQ alignment policies have distinct tail-latency-versus-throughput curves, not just different means — irq suppression achieves the best tails, packing the best balance. Network policy choice must be made on the tail-latency curve, not throughput alone, corroborating the static-beats-DIM finding with mechanism-level detail.
