# Wave: entry 2208 (2026-12-25)

## 2208. dual-socket epyc prefill doubles with numa distribute while token generation stays flat: decode is bandwidth-bound not compute-bound — generation unaffected by added sockets — platform measurement — https://github.com/ggml-org/llama.cpp/discussions/11733
- Grade: A- (controlled platform measurement)
- Bucket: numa. The phase-split numa evidence on server hardware: adding a socket helps compute-bound prefill and does nothing for bandwidth-bound decode — actually memory bandwidth scales only 74-92 percent of theoretical when doubling sockets. Hardware scaling for inference is phase-selective: decode-facing capacity doesn't improve with sockets the way prefill does. Bandwidth fraction of peak also varies 74-92 percent across platforms.
