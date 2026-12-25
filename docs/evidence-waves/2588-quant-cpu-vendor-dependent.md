# Wave: entry 2588 (2026-12-25)

## 2588. quantization kernel speedup cpu vendor dependent: llvm best on intel, gcc different ordering, ryzen memory speed inverts unpack strategy value — cache size determines optimum — measurement across platforms — https://ceur-ws.org/Vol-4130/paper109.pdf
- Grade: B+ (controlled measurement)
- Bucket: inference-architecture. Cross platform kernel measurement: optimal unpacking strategy depends on l3 cache size, memory speed, fma unit count, and compiler — intel and amd invert the ranking. Even within cpu inference there is no universal best implementation — the no universal configuration evidence extends inside kernel microarchitecture.
