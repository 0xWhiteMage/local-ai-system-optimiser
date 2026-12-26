# Wave: entry 5565 (2026-12-26)

## 5565. tensor parallelism cuts inter token latency from 184 to 86 milliseconds versus pipeline on dual spark because both gpus compute each layer simultaneously rather than serially making tp the latency winner despite traffic — controlled measurement — https://andrewmyersai.substack.com/p/tp-vs-pp-on-two-dgx-sparks

- Grade: B+ (controlled measurement)
- Bucket: gb10. serving-evidence. IMPORTANT TENSION the tp latency win contradicts entry 5351 pp decode win because tp parallelizes within layer while pp serializes making the winner workload and batch dependent — measured. honest tension preserved.
