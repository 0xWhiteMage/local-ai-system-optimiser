# Wave: entry 2611 (2026-12-25)

## 2611. multi node inference latency non monotonic in gpu count: rises crossing node boundary, decreases 8 to 16, rises again — neither framework shows ideal strong scaling — sc measurement — https://sc25.supercomputing.org/proceedings/posters/poster%5Ffiles/post253s2-file3.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: inference-architecture. The scaling behavior measurement that defies intuition: latency does not even monotonically respond to gpu count — communication topology effects dominate over compute division. All reduce message sizes differ 2000x between prefill and decode phases — the two phases scale oppositely, replicating the prefill decode divergence evidence at cluster scale. Multi node deployment requires measurement per configuration, not extrapolation.
