# Wave: entry 4022 (2026-12-26)

## 4022. stream-reported bandwidth understates actual hardware traffic by 14-17 percent because write-allocate cache policy adds invisible read traffic: bandwidth measurements are convention-dependent — measurement — https://acm-stag.literatumonline.com/doi/10.1145/3772287

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. The bandwidth convention gap quantified: application-visible traffic and memory-controller traffic differ structurally because caching semantics add traffic invisible to software — bandwidth numbers need convention specification. Memory traffic is bigger than software measures. Bandwidth accounting is layer-dependent.
