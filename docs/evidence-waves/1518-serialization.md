# Wave: entry 1518 (2026-12-24)

## 1518. serialization format choice swings inter-service latency 80+ percent: avro protobuf thrift reduce median delay 80-84 percent versus json — distributed benchmark — https://doi.org/10.23939/acps2024.02.089
- Grade: B+ (controlled distributed benchmark)
- Bucket: serving-overhead. Serialization is a first-order network cost: binary formats reduce median distributed latency 80-84% versus JSON at scale. Text serialization in the serving path is a measurable tax — API format decisions are latency decisions.
