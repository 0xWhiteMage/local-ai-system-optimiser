# Wave: entry 2000 (2026-12-25)

## 2000. numa remote-access ratio directly measured in llama.cpp decode: slow generation shows rma/lma 1.4 and cpi 2.97 versus fast at 0.0 and 1.87 — weight placement decides — production investigation — https://github.com/ggml-org/llama.cpp/discussions/11733
- Grade: A- (production root-cause with hardware counters)
- Bucket: numa. The numa mechanism caught in the act with numatop counters: identical workload, identical machine — the only difference is where the weight pages landed at load time, and remote accesses cost 59 percent more cycles per instruction directly. Confirms the load-time-decides-decode evidence with hardware-counter mechanism detail. On dual-socket hosts, first-touch placement at model load is the decode-speed decision — before any os tuning enters the picture.
