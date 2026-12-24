# Wave: entry 1193 (2026-12-24)

## 1193. vllm offloading achieves under 5 percent of gh200 c2c theoretical bandwidth; c2c itself saturates at 200+200 gb/s limited by dram — SuperInfer MLSys — https://proceedings.mlsys.org/paper_files/paper/2026/file/07fd64f9316f40193c6a4d87d8afa011-Paper-Conference.pdf
- Grade: A (peer-reviewed, fine-grained full-duplex characterization)
- Bucket: offload-reality. Production-grade offload engines waste the hardware: vLLM achieves only ~10 GB/s on GH200 — under 5% of C2C theoretical peak — regardless of transfer size, while a full-duplex implementation saturates 200+200 GB/s where the limit shifts to the Grace DRAM subsystem. Interconnect capability means nothing without engine-level full-duplex transfer design; the bottleneck migrates to DRAM once the software stops blocking it.
