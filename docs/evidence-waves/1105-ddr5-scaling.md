# Wave: entry 1105 (2026-12-24)

## 1105. ddr5 4800-to-6000 mt/s gains 17 percent generation; unstable 6200 overclock gained little more — retrivium case analysis — https://retrivium.ai/journal/ddr5-cpu-inference-two-dimm-profile-generation-stability-case/
- Grade: B (bounded single-machine comparison, stability-tested, methodology caveats documented)
- Bucket: memory-speed. Matched two-DIMM CPU inference: 4800 to 6000 MT/s moved Mistral 9.66 to 11.34 tok/s (+17%) and Llama 4.00 to 4.74 (+18.5%); the 6200 overclock failed OCCT stability. Memory transfer rate scales decode near-proportionally within stability limits — validating the below-rated-memory detection while confirming overclocking's risk profile.
