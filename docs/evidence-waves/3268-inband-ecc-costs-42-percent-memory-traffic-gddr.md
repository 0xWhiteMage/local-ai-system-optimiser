# Wave: entry 3268 (2026-12-26)

## 3268. in-band ecc on gddr memory increases memory accesses 41.9 percent on average and up to 96.9 percent: reliability consumes bandwidth directly on consumer-class gpus — measurement — https://www.computer.org/csdl/proceedings-article/micro/2024/505700a324/22nizxj9Bok

- Grade: A (peer-reviewed measurement)
- Bucket: memory-hardware. The hidden bandwidth tax quantified: gddr ecc is not free — redundancy reads consume the same memory bus as data. Spec-sheet bandwidth overstates usable bandwidth on ecc-protected gddr parts. Explains part of consumer-gpu memory bandwidth gaps in practice: the reliability mechanism is bandwidth-sharing. Memory-bound decode inherits the tax.
