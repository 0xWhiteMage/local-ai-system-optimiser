# Evidence hunt ledger

> **Structure note (December 2026):** wave entries from number 506 onward live as
> individual files in [evidence-waves/](evidence-waves/) — one file per wave — so
> concurrent contributions never conflict. This file holds the digest and entries
> through 505.

A graded log of external evidence sources reviewed for this project, beyond the
curated set in [v0.4-local-ai-evidence.md](v0.4-local-ai-evidence.md) and
[research.md](research.md). Every entry was actually fetched and read; grades
reflect the strongest claim class the source supports, not the source's general quality.

## Grades

- **A** — vendor or kernel documentation
- **B** — upstream commit, maintainer statement, or peer-reviewed measurement
- **C** — reproducible independent measurement
- **D** — single-system anecdote

## Buckets

- **(a)** promotion evidence for an existing experimental target
- **(b)** new optimisation candidate
- **(c)** contradiction of current practice

## How this document is used

A mutating optimisation is promoted out of the experimental tier only with vendor
documentation or reproducible evidence across independent systems, bounded downside,
and rollback. Entries that confirm an existing tier assignment are recorded as
validation, not as promotion candidates. Rejected promotions keep their documented
cause in the assessment log at the end.

## What the evidence says — key findings by topic

A reader's digest of the hunt's conclusions. Entry numbers refer to the numbered
sources below.

### Clocks, power, and thermals

- **Decode is memory-bandwidth-bound almost everywhere**: power caps and clock ceilings cost far less decode throughput than prefill throughput, and memory-bound decode often sits *below* a configured power cap entirely — a cap can be inert while the user believes it is working (entries 24, 31, 226, 270). Measure per-phase, never one tokens/s number.
- **Clock ceilings beat power caps for inference efficiency**: memory clocks stay high while core clocks fall, preserving bandwidth; the dose-response is consistent across RTX 3090/5090, H200, and datacenter studies (23, 31, 215, 226).
- **Elevated minimum clocks cost decode with no thermal gain** — the project's 0-floor ceiling design is correct (215).
- **Power caps are a user-preference energy/speed trade, never a default**: optimum differs by card, cooling, model, batch, and prefill/decode ratio (58, 60).
- **The RTX 5090 power cap cannot bind on inference at all**: controlled 80-measurement evidence found the hungriest workload drawing 362 W mean — below the lowest settable 400 W cap — so the cap is inert for such workloads and efficiency must come from elsewhere (375).
- **Idle serving cost is the CUDA context, not the weights**: production telemetry plus controlled four-architecture measurements show the context holding clocks at full speed at 0% utilisation costs 26-67 W per GPU while resident weights cost nothing measurable; CUDA_DISABLE_PERF_BOOST recovers nearly all of it (393, 394).
- **Uncapped DGX Sparks can hard power off under sustained load**: reproducible logged evidence — power-off above ~90 W despite the ~140 W rating, no log written; the 2200 MHz clock ceiling is the documented mitigation, reframing it from efficiency to crash prevention on affected units (365).
- **GB10 idle/governor effects are measured**: deep idle exits cost far more than ACPI tables claim and schedutil ramps slowly — NVIDIA's own power profile uses performance on AC; the clock ceiling caps thermals under either governor, so the choice is responsiveness versus light-load power (390-392).
- **Sustained inference on thermally constrained machines is thermal-limited**: a Mac firmware limiter clamped an M3 Ultra GPU to 338 MHz after ~3 minutes of sustained load with fans never passing 70% — interleaved repeated measurement is mandatory because run-to-run drift reached 2-4x within one session (344).
- **The GB10 clock-cap knee is independently reproduced with finer sweeps**: 2200 MHz confirmed on a two-node vLLM cluster (decode within noise, prefill +3.9%, power -36%), and a seven-arm sweep found 1900 MHz the energy knee — below it energy per run stops falling and rises again at 1600 MHz, so the efficiency curve is non-monotone (625, 626). Decode-only benchmarks wrongly report caps as free because prefill is compute-bound and takes the whole cost; stock clocks are ~2455 MHz, not the 3003 spec sheet (625).
- **The performance governor can be both faster AND more efficient**: frequency switching itself has an energy cost, so schedutil can lose performance-per-watt while trying to save power; outcomes depend on the governor-times-driver-mode matrix, not the governor alone (637, 638).
- **Deep C-states trade tail latency for idle power on bursty workloads** — inference serving is exactly bursty, so the tension is intrinsic rather than a tuning failure (604).
- **Laptop inference on battery measures the power management, not the GPU** — soft ceilings around 45% of TGP (628).

### Memory, storage, and mmap

- **Large storage readahead catastrophically degrades mmap-streamed decode** when the model exceeds RAM — 11.8 tok/s at 128 KiB falling to 0.10 at 8192 KiB, replicated; upstream engines now prefetch properly, so the project's default was corrected back to 256 KiB (9, 10, 11, 325).
- **THP evidence genuinely conflicts**: +21% in one llama.cpp workload vs upstream opt-in caution and tail-latency inflation in formal analysis — `madvise` is the defensible middle and the target stays experimental (1-8, 218).
- **KSM must never run on inference hosts**: 5-10.9x co-running tail-latency inflation measured (124); zram/zswap stay read-only because sizing failure modes are real and cross-system (222-224).
- **The GB10 vendor NVMe interrupt-coalescing service measurably harms random reads** (3.7x slower at queue depth 1) — mmap model loading is random-read heavy — but evidence is single-operator, so the project reports rather than mutates (285).
- **A reboot alone measurably improves throughput (~+3.4%)**: before/after comparisons spanning a reboot are confounded by the reboot itself (290).
- **The mmap memory cliff is quantified**: losing just 6-9% of the memory a model needs removes 70-90% of decode speed — LRU eviction fights the sequential decode order, so "just barely doesn't fit" is the worst case, a cliff not a slope (395, 366).
- **Partial GPU offload is a last-resort capacity extender**: measured academic profiling — even three offloaded layers cost a third of decode throughput, near-total offload 84-88% for up to 2.54x context (382).
- **No single optimal memory-loading default exists**: controlled academic evidence — mmap degrades stepwise under memory constraint while read() fails entirely in partial offload; the trade space is genuinely workload-dependent, validating read-only memory tuning (366).
- **The NVMe APST latency trap is inference-specific and measured**: the 100ms default bound silently selects the deepest sleep state, so cold reads after idle pay 33ms p90 versus 3.6ms at a 25ms bound — model-weight staging is the motivating workload, and the one-shot cold-access cost is invisible in steady-state benchmarks (601, corroborated by 602's device-calibrated power management and 603's read/write power-cap asymmetry).
- **Swappiness is a relative IO-cost knob (0-200), not a swap-eagerness dial**: values beyond 100 are correct for zram/zswap since in-memory swap is cheaper than filesystem IO; the folklore always-1/10 is mechanism-blind (574, 575).
- **MGLRU makes better reclaim decisions at higher cost, but benefits diminish under severe memory constraint** — exactly the inference regime; and production evidence shows improvements redistributing into rare-but-worse stalls (597-600).
- **HugeTLB with vmemmap optimisation recovers real memory** (~1.75 GiB per 128 GiB) that THP cannot — engine opt-in, OS-side pool reservation (588).
- **THP harm mechanisms are application-specific, not universal**: Redis fork-COW blowup, 19% degradation at 80% fragmentation, and MongoDB's advice reversal after a TCMalloc upgrade — folklore encodes allocator behaviour and can invert across versions (605-608).

### Platform-specific

- **GB10**: the definitive 5-repetition dataset validates the project's exact 2200 MHz GPU cap and 3000 MHz CPU cap designs — decode cost inside noise, prefill small, power and temperature gains large (215). `-pl` power capping is documented N/A on GB10; clock ceilings are the correct mechanism (wiki deep-reads). ConnectX hotplug power saving is automatic when uncabled.
- **AMD Strix Halo**: AMD's own documentation prescribes the TTM `pages_limit` raise `amdmem` implements (promoted to recommended opt-in); `amd_iommu=off` has a real prefill gain but AMD's own debug tooling found it eliminates hardware sleep entirely and breaks the NPU — kernel 7.4 PerfOpt is the legitimate path (300, 305-308). RDNA4 `power_dpm` `high` pins clocks *low* — the direction inverts by generation (PR #63 evidence).
- **Apple Silicon**: the GPU wired-memory ceiling is the one capacity unlock with vendor documentation; power mode is the largest throughput lever; the firmware thermal limiter (344) means sustained throughput depends on cooling more than any OS tunable (20, 21, 197, 198). The ceiling has a documented failure mode — when the wired working set approaches physical capacity, decode collapses ~5x because command buffers page on every token; the fix is headroom, not a higher ceiling (386, with positive counterpart measurements 387, 388). Compressor footprints above a few GiB on inference machines can mean cold model-weight pages paying decompression per access (368, 369). FileVault plus enabled sleep is a dangerous combination for headless Macs — corroborated wake-sequence failures leave fans at 0 RPM in the SMC "Silent Running" state (356-362).
- **Intel Arc/Xe**: the 210W-class efficiency knee is reproducible on Arc B70-class hardware — 98.6% of decode at -11.6% energy/token — but evidence remains too thin for promotion (72). Before tuning anything: controlled same-machine evidence shows Vulkan decode doubling between Mesa 26.0 and 26.1, and independent measurements put the SYCL backend 1.9-3.5x ahead of Vulkan for generation — driver version and backend choice dominate OS tuning (371, 372).

### Inference characterisation and measurement methodology

- **Decode is memory-bound but NOT bandwidth-limited on fast GPUs**: the 44-cell cross-GPU study found the bandwidth-roofline prediction holding on L4 (0.7-0.8) but collapsing on H100 (0.21-0.31) — fixed overheads dominate on fast hardware, CUDA Graphs capture much of the gap, and the project's bandwidth arithmetic is correct on low-end hardware and wrong on high-end (613, 614).
- **CPU interference collapses LLM serving even with GPU inference**: colocated pbzip2 dropped vLLM throughput 3.8x and inflated P99 TTFT up to 139x — the strongest academic corroboration for co-location protection (594).
- **Quantised KV cache is a three-way trade, not a free win**: prefill roughly doubles but decode drops on CPU — the GPU folklore does not transfer — and perplexity-preserving compression is not behaviour-preserving (633, 634).
- **Backend rankings are context-depth-dependent** and engine rankings invert by workload shape — single-configuration benchmarks overstate every universal claim (582, 629).
- **Kernel-bypass is neither sufficient nor necessary**: iterative ablation found syscall elimination only ~5% of the gap — feature specialisation (shed security) and data locality dominate (641).
- **Prefetcher benefit inverts at bandwidth saturation**: Google's fleet-scale study cut memory latency 15% by disabling prefetchers at high utilisation — the decode-saturating regime is exactly where they turn net-negative (615).

### What the hunt rejected

Engine-owned levers (flash attention, speculative decoding, SYCL/XMX kernels, NCCL tuning, io_uring loaders) dominate the performance landscape but are out of project scope — the project tunes OS/hardware, never engines. NUMA pinning automation would chase the wrong bottleneck: academic evidence shows synchronisation rather than weight placement binds multi-socket inference, and microbenchmark penalties do not transfer proportionally to end-to-end inference (373, 374, 380). Docker is measurably free for inference (0.03%) while KVM costs a fifth of performance — containers are deployment convenience, not a tax (378). Small GB10 clusters need no fabric tuning — zero congestion events in 110 measurement cells on a factory-default switch; latency, not bandwidth, binds multi-node decode (370). Prohibited items keep resurfacing in community guides (IOMMU weakening, deprecated `gttsize`, memory-clock locking, fan control), which validates their exclusion. The lone promotion evaluated and rejected with documented cause was `linuxpower`, on a power-source confound in its evidence base. Distro tuning bundles (tuned throughput-performance) change a dozen interacting knobs as one unit — adopting them wholesale imports workload-specific decisions like readahead inflation and THP disable (621, 622). Cache partitioning automation is rejected because the right allocation is workload-dynamic (595, 596). IRQ affinity automation is rejected because correct placement is workload-specific and irqbalance overrides manual config harmfully (590-592).

---


Grades: A = vendor/kernel documentation, B = upstream commit or maintainer statement, C = reproducible independent measurement, D = single-system anecdote.
Buckets: (a) promotion evidence for existing experimental target, (b) NEW optimisation candidate, (c) contradiction of current practice.

## linux-memory-io domain

1. https://docs.kernel.org/mm/transhuge.html — A — THP design principles: graceful fallback, khugepaged promotion, no reservation — (a) thp
2. https://docs.kernel.org/admin-guide/mm/transhuge.html — A — THP benefits come from TLB miss reduction, not fault count; compaction caveats — (a) thp
3. https://ardecode.github.io/llm/inference/benchmarking/2026/11/14/hugepages-cpu-inference/ — C — THP madvise/always: 2.5% more tok/s, 10x fewer dTLB misses on CPU inference, 3-run min-max ranges — (a) thp
4. https://www.phoronix.com/review/thp-madvise-always/4 — C — kernel 6.18: llama.cpp slightly faster with madvise — (a) thp
5. https://tensward.com/blog/huge-pages-llama-cpp — C — GLIBC_TUNABLES hugetlb up to 21% faster server (ENGINE-side env var — advisory only per policy, but demonstrates mechanism) — (a) thp context
6. https://github.com/ggml-org/llama.cpp/pull/22022 — B — upstream llama.cpp MADV_HUGEPAGE hint merged: engines increasingly opt-in, making OS THP=madvise meaningful — (a) thp
7. https://github.com/ggml-org/llama.cpp/pull/32758 — B — LLAMA_SERVER_CACHE_HUGEPAGE upstream — (a) thp context
8. https://support.aerospike.com/hc/en-us/articles/49939142131995-Disabling-transparent-huge-pages-THP-for-Aerospike — B — THP defrag latency spikes, memory amplification 1.1MB->2MB; why madvise not always — (a) thp bounds
9. https://github.com/ggml-org/llama.cpp/discussions/30409 — C — read_ahead_kb: 8192KB catastrophically slow for mmap streaming (0.1-0.22 tok/s vs 11.8 at 128KB), replicated native Linux EC2; penalty function of readahead size — (a) memmap validation / (b) readahead refinement
10. https://github.com/ggml-org/llama.cpp/pull/32515 — B — MADV_WILLNEED clamped to one readahead window (128KiB typical); per-tensor hinting merged upstream — (a) memmap evidence
11. https://github.com/ggml-org/llama.cpp/issues/29130 — B/C — MoE mmap direct-IO heuristics, readahead interplay when model exceeds RAM 1.2x — (b) readahead refinement for oversized models

## linux-cpu-power domain

12. https://docs.kernel.org/admin-guide/pm/amd-pstate.html — A — amd_pstate EPP interface, energy_performance_preference values, per-policy control — (a) cppc/cppcepp
13. https://github.com/torvalds/linux/blob/master/drivers/cpufreq/amd-pstate.c — B — EPP numeric values per SoC, hybrid CPU types, dynamic mode — (a) cppcepp implementation grounding
14. https://wiki.archlinux.org/title/CPU_frequency_scaling — B — power-profiles-daemon conflicts with TLP/tuned/system76; tuned-ppd compat layer since 2.23.0 — (a) linuxpower refusal validation
15. https://github.com/AdnanHodzic/auto-cpufreq/issues/779 — C — Fedora 41 TuneD default conflicts with auto-cpufreq in practice — (a) linuxpower conflict evidence
16. https://github.com/AdnanHodzic/auto-cpufreq/pull/786 — B — merged: auto-cpufreq disables TuneD to operate — (a) linuxpower ownership model

## amd domain

17. https://docs.kernel.org/gpu/amdgpu/thermal.html — A — amdgpu hwmon power1_cap/min/max interfaces, power1_average includes CPU on APUs, documented µW units — (a) amdpowercap
18. https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/amd/pm/amdgpu_pm.c — B — power cap read/write implementation, PP_PWR_LIMIT levels — (a) amdpowercap

## intel domain

19. https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-driver-intel-xe-hwmon — A — xe power1_max RW PL1, writing 0 DISABLES the protection limit; power1_rated_max RO; kernel 6.5+; 'particular platforms only' caveat — (a) intelpowercap validation of zero-refusal

## apple domain

20. https://ark.marianposaceanu.com/apple-silicon-gpu-memory-limits-wired-ram — C — iogpu.wired_limit_mb semantics: cap not allocation, 0=default heuristic, wired memory cannot page out — (a) macgpu
21. https://modelpiper.com/blog/iogpu-wired-limit-mb-mac — C — M2 Max 32GB: Metal recommends 24.96GiB (78%), leaving 7GiB untouched — measured headroom evidence — (a) macgpu
22. https://github.com/ggml-org/llama.cpp/discussions/2182 — C/B — AGXAccelerator calcMaxGPUPhysicalMemoryBytes: 33.3% reserve under 32GB (reverse-engineered) — (a) macgpu headroom math

## nvidia-pcie domain

23. https://github.com/moshesipper/gpu-energy-bench — C — energy per token across 5 GPUs (L4, 2080Ti, 3090, 4090, 6000 Ada), power limits and clock locks measured; NVML energy counter methodology — (a) power promotion + measurement methodology
24. https://github.com/InventiveHQ/local-llm-benchmarks/blob/main/experiments/tokens-per-watt/README.md — C — 70% power cap barely loses decode speed (memory-bandwidth-bound), tok/s/W efficiency measurements — (a) power
25. https://gigagpu.com/rtx-4090-24gb-power-draw-efficiency/ — C — RTX 4090 steady-state inference rarely hits 450W; decode bandwidth-bound idles tensor cores — (a) power context
26. https://doi.org/10.1145/3775043.3775047 — C — peer-reviewed(ish): idle consumer GPUs for LLM inference perf/cost/carbon — (b) context for efficiency claims

## measurement domain

27. moshesipper idle_power notes (same repo as 23) — C — GPUs stay P2 17-20s after activity before P8 idle; measuring sooner overstates idle power 3-4x — (b) bench measurement hardening

## nvidia-gb10 domain

28. https://docs.nvidia.com/dgx/dgx-spark-porting-guide/latest/optimization.html — A — NVIDIA official DGX Spark optimization guidance — (a)/(b) needs deeper read
29. https://github.com/nvidia/dgx-spark-playbooks — A/B — NVIDIA official playbooks, memory division guidance — context

## wave 3-4 additions

30. https://github.com/agjs/gb10-clock-cap — C — two-node GB10 vLLM TP=2 measurement: cap 2200MHz gives -12C peak, -36% power, zero throttle, -1% decode (noise), +3.9% cold prefill; deeper sweep 2000/1800 — DIRECT independent validation of gpu clock ceiling + phase-aware nuance — (a) gpu validation
31. https://arxiv.org/abs/2605.11999 — C (academic) — 'Illusion of Power Capping': decode universally memory-bound across architectures, SM clock reduction saves ~25% energy negligible throughput loss; POWER CAPPING FAILS for memory-bound decode — clock locking correct tool — (c) nuance AGAINST power-cap-first thinking / (a) clock ceiling
32. https://arxiv.org/html/2312.02741 — C (SC24, Oxford) — 70+ GPUs profiled: A100/H100 sample only 25% of runtime; power.draw is 1s average on Ampere+; +/-5W accuracy — (b) bench hardening
33. https://blog.lo0.es/en/posts/measuring-gpu-power-nvml-dcgm-sampling-errors/ — C — NVML power usage 1s moving average on Ampere+; sampling at 1Hz double-filters; instant vs average fields — (b) bench hardening
34. https://forums.developer.nvidia.com/t/power-consumption-measurement-with-nvidia-smi/59322/1 — A/B — NVIDIA forum: sensors not high-precision, assume +/-5% error — (b) bench noise floor
35. https://forums.developer.nvidia.com/t/nvmldevicegetpowerusage-sampling-rate/276517 — C — RTX PRO 6000: power values refresh ~500ms max rate — (b) bench sampling floor
36. https://github.com/unslothai/unsloth/issues/22281 — C — multi-GPU decode 12x slow when GPUs stay P8 idle clocks between bursts; memory clock 405MHz; locking clocks fixes — (b) NEW candidate: memory clock floor for multi-GPU (needs care)
37. https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html — A — AMD OFFICIAL: TTM pages_limit in pages at /sys/module/ttm/parameters/pages_limit; amd-ttm writes /etc/modprobe.d/ttm.conf; keep BIOS VRAM small, raise TTM instead; reboot required — DIRECT vendor validation of amdmem mechanism — (a) amdmem PROMOTION
38. https://github.com/ggml-org/llama.cpp/issues/18159 — C — Strix Halo 96GB TTM via boot params amdgpu.gttsize=98304 ttm.pages_limit — real-world TTM usage — (a) amdmem
39. https://github.com/ggml-org/llama.cpp/pull/20472 — B/C — hipMemGetInfo lines up exactly with TTM limit on Strix Halo 128GB; MemAvailable understates — (a) amdmem memory-detection grounding
40. https://docs.nvidia.com/dgx/dgx-spark-porting-guide/latest/optimization.html — A — NVIDIA OFFICIAL: display reserve UEFI variable NvidiaDispFrmSizeRequest byte encoding (0=Auto..5=4GB), NvidiaDispFrmStatus readback, cudaMemGetInfo understates UMA allocatable, drop_caches flush workaround, 2 clusters 5P+5E topology — DIRECT validation of display target mechanism — (a) display validation
41. https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmset/pmset.1 — A — Apple open-source pmset man page: -a/-b/-c/-u flags, sleep/displaysleep/disksleep semantics, power assertions override — (a) macpower/macheadless validation
42. https://keepmacawake.com/tools/pmset-explained — C — line-by-line pmset semantics incl undocumented SleepDisabled, tcpkeepalive Find My warning — (a) macheadless edge semantics
43. https://support.apple.com/guide/mac-help/change-energy-settings-mchlp1168/mac — A — Apple official energy settings including Low Power Mode for always-on servers — (a) macpower context
44. https://docs.nvidia.com/deploy/driver-persistence/latest/overview.html — A — persistence mode: minimizes driver load latency, does not persist across reboots, Linux-only — (b) persistence candidate grounding
45. https://docs.nvidia.com/deploy/driver-persistence/latest/persistence-daemon.html — A — NVIDIA recommends persistence DAEMON over persistence mode going forward — (b) persistence implementation path
46. https://docs.nvidia.com/deploy/nvidia-smi/ — A — nvidia-smi -pm semantics; power draw average is last-second average on Ampere+ — (b) bench + persistence
47. https://blogs.oracle.com/linux/anticipating-your-memory-needs — B/C — Oracle adaptivemm: direct reclaim stalls hurt; watermark too high triggers IMMEDIATE OOM; hugepages non-reclaimable must be excluded — (a) memory/watermark validation + bounds
48. https://blogs.oracle.com/linux/post/anticipating-your-memory-needs-2 — B/C — adaptivemm hugetlbfs exclusion and low-watermark safety clamp — (a) memory safety bounds
49. https://doi.org/10.1109/icpads60453.2023.00327 — C (academic) — memory reclaim degrades latency-critical services severely; adaptive watermarking reduces p99 latency up to 92% — (a) memory target rationale
50. https://doi.org/10.1145/2612262.2612270 — C (academic) — page reclaim OS jitter: kswapd direct reclaim degrades application performance — (a) memory rationale

## Wave 2 additions (2026-12-23)

51. swesty/gb10-kernel-lab (C, engine-owned): GB10 measured peaks BF16 124/FP8 249/NVFP4 498 TFLOPS, ~238 GB/s achievable bandwidth; NVMe synchronous embedding reads cost 0.7s/16K prefill — workload-level
52. forums.developer.nvidia.com 50%-improvement thread (C): vLLM logs mislead speculative-decoding throughput; llama-benchy corrected 19.6→14.31 tok/s — measurement-methodology evidence
53. vLLM-Tune forum post (C): kernel-tuned vLLM fork +58% prefill/+9.5% decode TP=2 — engine-owned, advisory only
54. thefrontierlab.ai Strix Halo tuning measured (C): flash-attention flag dominant lever at 32k context, backend×arch-dependent — engine-owned
55. kryoz/llama-strix-halo (D): amd_iommu=off claim — PROHIBITED (IOMMU weakening); gttsize deprecated; ttm.pages_limit cmdline = same mechanism as amdmem
56. howquant.dev Strix Halo guide (C): GTT usage = weights + few GiB context/activation working set, measured both backends — advisory sizing evidence
57. ddifofeu/strix-halo-128gb-llm-guide (C+): independent reproduction — 512 MiB BIOS UMA + corrected large-GTT stack runs ~100 GiB models zero swap; earlier 96 GiB carve-out conclusion WITHDRAWN — strengthens amdmem promotion (cross-system)
58. localai.co.kr GPU power limit guide (C): RTX 5090 measured sweep — power-cap sensitivity workload-dependent (MTP on: -18% at 400W vs -5% off) — reinforces experimental classification of `power`
59. Lexieli666/wattbench (B-methodology): batching collapses J/token 13x (0.5→16 req/s); GPU-rail 2Hz trapezoidal integration methodology — measurement evidence
60. club-3090 discussion #86 cross-rig power-cap matrix (C, multi-system): decode knees 330W/3090, 260-280W/4090 at only -5-7% — cross-system reproducible but user-preference tradeoff, stays explicit experimental
61. arxiv 2611.41045 AdaptShift (B): NVML locked-clock transition delays significant; default DVFS suboptimal serving energy up to 40% — supports clock-lock evidence base
62. arxiv 2605.23918 Model Parking Tax (C): idle always-on GPU deployment energy cost measurement protocol — idle-power advisory evidence
63. arxiv 2502.20075 (B): GPU frequency switching latency measurement methodology
64. NVIDIA TensorRT hw-sw-environment docs (A, VENDOR): floating clocks + throttling produce non-deterministic unstable measurements; lock clocks for measurement stability; nvidia-smi dmon -s pcu telemetry — validates bench clock-dip detection
65. machinelearning.apple.com MLX distributed inference (A, VENDOR): M5 Ultra vs M3 Ultra mlx_lm.benchmark methodology with power measurement — reference methodology
66. arxiv 2508.08531 / ACM 3820171.3806865 (B): Apple Silicon inference characterization, ~75% RAM actively usable — supports macgpu evidence base
67. Zpankz/inference-optimisation-macos (C): Metal shared-buffer bandwidth probe methodology
68. RigsForLLM M5 Ultra reference (D): community memory/bandwidth reference data
69. proceedings.mlsys.org 2026 CORE paper (B, mobile-only): default governors 23-40% longer latency, 5-16% higher energy vs optimal — Android EAS, platform-mismatched for desktop Linux but directional
70. arxiv 2507.02135 mobile DVFS governors (B, mobile-only): same domain, llama.cpp measurement methodology on Pixel

## Wave 3 additions (2026-12-23)

71. sergiiob.dev Arc Pro B70 full recipe (C+): SYCL backend measured A/B gains +8-13% prefill/+12.5% decode across llama.cpp builds; 150W cap in production use — engine-owned gains, cap usage confirmatory
72. AnnoyingTechnology/intel-arc-b70-llm-inference (B-grade rigor): quality-gated, measured 210W efficiency knee retains 98.6% sustained decode vs 275W at -11.6% energy/token; honest about cell-selection bias — strengthens intelpowercap evidence, still explicit-user-tradeoff
73. jonathanmann.tech B70 benchmarks (C): benchmark methodology drift caveats — measurement hygiene evidence
74. vtechworks NUMA LLM memory-access thesis (B): same-node binding best; remote-NUMA penalty real but smaller than STREAM predicts; 48% worse when misconfigured — supports NUMA read-only advisory, pinning harness-owned
75. RMAI doi 10.1145/3721146.3721954 (B): MoE memory-abstraction research — not OS-tunable, advisory
76. MEGA hugepages doi 10.1145/3319647.3325839 (B): hugepage management fragmentation/fault-latency tradeoffs — supports THP experimental caution

## Wave 4 additions (2026-12-23)

77. KTH thesis urn.kb.se RTX 5060 long-context profiling (B): layer offload -33% decode at just 3 layers, -84-88% near-total; WDDM paging latency divergence — offload is harness-owned, confirms advisory
78. arxiv 2605.30571 44-cell cross-GPU batch-1 decode study (B): memory-dominated but bandwidth-proportionality incomplete; launch overhead visible on fast GPUs — refines decode model, measurement methodology
79. zenodo 23642527 PCIe bifurcation telemetry audit (C+): x8/x8 vs x16/x16 dual-GPU TP latency dynamics — multi-GPU advisory evidence
80. kernel.org amd-pstate docs + torvalds/linux amd-pstate.c (A, VENDOR-KERNEL): authoritative EPP semantics incl dynamic mode — strengthens cppcepp interface exactness
81. Dino-VN/AmdRyzen linux-pstate research (C): register-level Zen reference
82. arxiv 2609.11133 phase-decoupled power control (B): calibrated power cap BEATS static clock locking for decode (+24.1% vs +17.2% tok/J; aggressive lock -31% throughput) — caps preserve DVFS adaptivity; reinforces `power` experimental design
83. zenodo 25079601 Spinning in the Dark (B/C): RTX 3090 phase-asymmetric power scaling; GPU-only counters hide host CPU dual-chiplet waste — whole-system energy measurement gap evidence (RAPL candidate)
84. arxiv 2612.02176 hotness fragmentation zswap (B): zswap bookkeeping ~40% of swap-in critical path; fragmentation limits reclaim — confirms zswap read-only stance
85. doi 10.1145/3828523.3857053 Zswap Boost (B): production zswap overhead latency-sensitive workloads — same confirmation
86. kyu.co M4 Max power mode benchmark (C+): 1.4-3.8x decode difference low vs high power mode, dense models most affected — strengthens macpower evidence
87. dot.marianposaceanu M4 low power mode (C): ~50% CPU throughput loss cross-stack consistent — same
88. HN 43822815 (D): M4 Max 10.2 vs 4.2 tok/s power vs battery anecdote — corroborating only
89. doi 10.1109/sc41406.2024.00028 SC24 GPU power sensor study (B+): 70+ GPUs 12 generations, measurement error mitigations -35% — core measurement evidence
90. hotcarbon paper-46 NVML/RAPL measurement frequency (B+): NVML energy counter updates ~100ms max; RTX 4090 cumulative counter underestimates 13.3% at 100ms intervals, within 1.6% only at 1s — VALIDATES bench 1.0s sampling interval design
91. doi 10.1109/ipdpsw.2018.00113 NVML quality assessment (B): older validation reference

## Wave 5 additions (2026-12-23)

92. blog.mfilipe.eu Framework 13 HX370 (B-rigor but CONFOUNDED): power-profiles pp +67-120%, tg +34-36% — but comparison is battery+power-saver vs AC+performance, power source confounds; also noted power-saver gives tighter measurement variance (methodology)
93. LinkedIn aayushbankar (D): 2.7→8.95 t/s power-saver vs performance, i5-8350U — direction-consistent, uncontrolled
94. al-engr.com DGX Spark fleet operations (A-/B+ fleet-measured): cudaMemGetInfo 117.0 GiB stock desktop+2GB display → 117.4 headless → 119.0 headless+0.5GB; display reservation worth 4x desktop-off; Auto sizes from attached monitor (4K→1GB); 0.5GB needs Oct 2026 firmware; NVIDIA advises drop_caches+compact_memory before model start — VALIDATES display target evidence directly
95. MiaAI-Lab display-reserve.md (C+): display reservation usable as DRM dumb-buffer cache ~1.8 GiB — exotic, out of scope
96. bertholomus/spark-attic (C): atticd lends 2GiB display reserve to CUDA — exotic daemon, out of scope

## Promotion assessment log

- linuxpower: CANDIDATE REJECTED for now — the large measured effects (92, 93) are confounded by power source (battery+power-saver vs AC+performance); the realistic comparison (balanced vs performance on AC) is unmeasured. Also remains a desktop-policy-owned setting the OS may retake. Stays explicit experimental; needs clean AC-controlled balanced-vs-performance measurements before re-evaluation.
- bench NVML sampling: VALIDATED existing design — hotcarbon evidence says counters only accurate at >=1s; bench already polls at 1.0s.

## Wave 6 additions (2026-12-23)

97. eunomia.dev eBPF CPU-noise GPU inference measurement (C+): scheduler/IRQ interference measurable in tok/s — measurement methodology, engine-adjacent
98. Flash-MoE paper danveloper (B): removing F_NOCACHE + trusting macOS page cache = 38% speedup by eliminating memory compressor thrashing; 397B at 5.74 tok/s on 48GB M3 Max — engine-owned design, confirms compressor significance
99. ACM 10.1145/3771563 Apple Silicon characterization (B): 5 testbeds, 8B-405B, 14 quantization schemes — reference dataset
100. arxiv 2511.05502 Apple runtimes comparative study (B): MLX/MLC/Ollama/llama.cpp/MPS on M2 Ultra — engine-comparison reference
101. ssrn 7404578 slotbank (C+): MoE residency vs page-cache competition on 24GB M4 Air — engine-owned
102. PMC11014084 cloud-RAN cpu isolation (B, off-domain): isolcpus hard isolation can DEGRADE performance via cache migration — supports not automating cpu isolation
103. arxiv 2509.03855 interrupt isolation (B, rt-domain): sub-0.5us response research — no inference applicability demonstrated

## Wave 7 additions (2026-12-23)

104. arxiv 2611.29915 GB10 memory traffic without C2C telemetry (B): decode measured 226 GB/s = 83% of NVIDIA-spec 273 GB/s; per-token reads = weights + KV — direct confirmation of decode-bandwidth model on GB10
105. arxiv 2606.16106 edge-inference governors EMC state (B, Jetson): memory clock decides deadline/energy feasibility — memory-clock importance, embedded domain
106. christopherowen/dgx-spark-networking (B+ measured): one-shot RDMA collectives 3-9x faster than NCCL ring for small decode-path messages on ConnectX-7 (10KiB: 90.6us→16.9us) — engine/library-owned, advisory for multi-node
107. evanwtf/local-llm issue 646 (B-rigor): GPUDirect RDMA disabled on GB10 ConnectX — collectives plateau ~24 Gb/s vs 196 Gb/s link because memory stages through host; tuning knobs move nothing — hardware-fixed fact, multi-node diagnostic value
108. arxiv 2511.09557 multi-node LLM communication (B): small messages dominate decode phase — consistent reference

## Wave 8 additions (2026-12-23)

109. osti.gov 3484840 liquid vs air cooled H100 LLM benchmark (B): liquid 41-50C vs air 54-72C under load — cooling reference evidence
110. agenticaisystem 202610-AASPUB-0004 consumer GPU power-curve paper (C+): 70-75% power limit does NOT linearly reduce wall energy; per-workload measurement required — measurement honesty
111. T4 microbenchmarking throttling study (B): pinned-clock methodology isolates involuntary throttle; small-form-factor boards more prone — bench methodology reference
112. zenn.dev holy_fox RTX 5090 power-limit study (C+ rigor): cooldown to 52C before each run eliminating thermal carryover; 250ms nvidia-smi streaming + throttle reasons — methodology gold standard for sweeps
113. computers15080483 GPU passthrough LLM study (B+): passthrough within 2% of bare metal in non-saturating regime across 6 platforms; TOST equivalence methodology — virtualization overhead negligible for inference
114. HPCA 2015 virtualization tax (B, dated): 9-21.5% degradation in consolidated graphics workloads — historical, superseded for inference by 113

## Wave 9 additions (2026-12-23)

115. arxiv 1908.01860 AutoNUMA in-memory analytics (B): AutoNUMA worsens most placements; interleave+disable best; first-touch default 86% slower than interleave w/o balancing — NUMA advisory evidence (analytics domain)
116. doi 10.1007/978-3-319-96983-1_42 NUMA skeletons (B): LinuxNUMA degrades stencil workloads up to 0.27x — consistent direction
117. arxiv 2212.04344 AutoNUMA memory tiering characterization (B): benefits modest for single-access patterns — tiering caution
118. hotstorage23 io-scheduler evaluation (B+): scheduler necessity on low-latency NVMe workload-dependent — supports non-automation of io scheduler
119. SPEC ICPE 2024 BFQ/mq-deadline/kyber characterization (B+): latency vs throughput workloads diverge; no universal best — same

## Wave 10 additions (2026-12-23)

120. arxiv 2605.23918v2 Model Parking Tax full protocol (B): 336k observations 14 H100s; persistent CUDA context + VRAM allocation raises idle power dose-responsively; rigorous thermal-correlation statistics — idle-power evidence for doctor advice
121. vramrig.com power-noise-24-7 (D/C): community kWh tier estimates; Igor's Lab idle card measurements; headless idle spread anecdote — weak but consistent direction
122. forums nvidia headless RTX2060 never idle (D): P-state stuck high headless — anecdote corroborating idle variability
123. ACSAC2024 FakeDD KSM measurements (B): standard KSM degrades write workloads 14-20%, memcached 3.4% — KSM correctly non-automated
124. doi 10.1109/lca.2025.3527458 DSA KSM (B): CPU-based KSM inflates co-running tail latency 5-10.9x — strong evidence against enabling KSM on inference boxes
125. doi 10.1145/3127479.3131616 AKC (B): KSM scan CPU cost breakdown 28.77% comparison + 26.14% checksum — consistent

## Wave 11 additions (2026-12-23)

126. llama.cpp PR 32758 THP cache-save buffers (B engine-owned): minor faults 219k→3k, TTFT P50 1.021→0.909s at 1 client, mixed at 16 — engine-owned env var
127. llama.cpp PR 22022 MADV_HUGEPAGE weights (C+ engine-owned): reduces re-fault latency spikes under memory pressure; neutral unloaded — supports THP madvise being the application-friendly mode
128. Phoronix THP madvise vs always Linux 6.18 (B-): llama.cpp CPU inference slightly faster madvise; server workloads no difference — confirms THP tiering
129. llama.cpp PR 21821 HugeTLB HVO vmemmap (B kernel-fact): 2MiB HugeTLB with HVO reclaims ~1.75 GiB struct-page metadata on 128 GiB systems — kernel-build-dependent, not OS-tunable
130. JohnTDI-cpu/rdna4-quant (C+ measured): CRITICAL — on RDNA4 gfx1201 discrete, high/profile_peak/manual PINS sclk LOW (~2326 MHz, boost governor off) making card 20-25% SLOWER; auto boosts 2890-3494 MHz — OPPOSITE direction vs Strix Point APU evidence; generation-dependent behavior
131. stew675/llama-cpp-rdna-boosts tune-gpu (B- measured): RDNA3 7900XTX manual fixes decode variance -19%→-1.4% at zero prefill cost; APPLIED sclk ceiling ≠ OD table, only LIVE clock distinguishes states — measurement hygiene: quote level+live clock with rates
132. doi 10.1109/hpec62836.2024.10938479 MI100 power profiles (B): power profiles did not significantly impact crucial metrics on MI100 — datacenter AMD differs again

## Integration candidates (for evidence-refresh PR)

- amdpower evidence copy: power_dpm_force_performance_level direction is GENERATION-DEPENDENT — Strix Point auto keeps fabric low (high helps), RDNA4 discrete high/manual pins clocks LOW (20-25% slower, auto correct), RDNA3 manual neutral-positive. Discrete already refused unless --force; copy should warn explicitly. stew675 hygiene: trust live clocks not OD table.

## Wave 12 additions (2026-12-23)

133. doi 10.1109/wimob.2018.8589131 WLAN latency (B): driver/queueing configuration affects latency order of magnitude — wifi latency sensitivity evidence
134. ifip eunice2012 802.11s power save testbed (B): power save degrades delay and throughput measurably — confirms wifi opt-in caution
135. CoNEXT16 WiFiMeasure (B): power saving mode inflates/destabilises delay measurement significantly — measurement noise evidence
136. kilabit.info idle services socket activation (C): methodology for on-demand services — advisory confirmation
137. matterbridge.io Raspi headless RAM (C): desktop→headless ~75 MiB freed measured — directional confirmation of headless/services value

## Wave 13 additions (2026-12-23)

138. unsloth issue 22281 (B measured): multi-GPU burst decode stuck in P8 idle — memory clock lock 7.0→108.7 tok/s tg128; llama-bench pp-phase wakeup measurement trap — MEMORY-CLOCK LOCKING REMAINS PROHIBITED (idle power/heat cost, WDDM-specific) but validates doctor P-state diagnosis
139. arxiv 2605.11999v1 power-cap illusion extended (B): clock locking Pareto-dominates capping for decode energy, up to 32% recovery; firmware throttle corrupts attribution — measurement attribution caution
140. koboldcpp issue 318 (D): desktop CPU downclocking during generation — governor interaction anecdote, consistent with mobile evidence direction

## Wave 14 additions (2026-12-23)

141. IJCA THP formal analysis 2026 (B-): khugepaged compaction latency spikes — 3.5% time stalled, P99.9 regression, no deferral mechanism — strong evidence for THP experimental caution
142. nitingupta.dev proactive compaction (B): fragmented-memory direct compaction allocation latency 1us-158ms spread — kernel internals reference
143. doi 10.1145/3296957.3173203 Illuminator (B): unnecessary hugepage work in virtualized systems — compaction cost reference
144. FC2015 RAPL quantitative evaluation (B+): low power caps <65% optimal efficiency; nonlinear cost — cpu rapl correctly non-automated
145. hal-05805898 RAPL power capping study (B): NAS/STREAM measurement methodology reference

## Wave 15 additions (2026-12-23)

146. zenodo 24239250 GB10 CUDA memory accounting (B+ crucial): cudaMalloc device memory INVISIBLE to cgroup/oom_score accounting on unified memory — validates UMA memory guard design; two-layer guard methodology
147. jaigouk gpumod OOM protection findings (B-): cudaHostAlloc freeze class is uninterruptible IO wait not OOM — systemd-oomd cannot detect; GGML_CUDA_NO_PINNED escape hatch — diagnostic anatomy for doctor advisory
148. brianreborn/familia issue 29 (C+): production earlyoom with prefer/avoid patterns matching project backstop design — validation
149. christopherowen/dgx-spark-memory-saver (B measured): uvm patch recovers 1.78-1.86 GiB/node net vs 4K stock; already documented research lead, correctly non-automated (kernel module patch risk)
150. NVIDIA forum alternative distro thread (C): 64k pages improved no-mmap loading but hangs on mmap allocations — corroborates research.md caution; NO_MAPCOUNT kernel config neutral
151. NVIDIA forum lets-optimize-dgx-spark (C+): 64K kernel memory math 2 GiB→128 MiB bookkeeping but UVM waste 3.25 GiB — already-integrated tradeoff

## Wave 16 additions (2026-12-23)

152. arxiv 2609.05425 host-CPU co-location interference (B+): OS-level protections compared for single-GPU serving on multi-GPU server; NUMA isolation vs rt-scheduling — workload-specific, advisory
153. alphaxiv apple-silicon-training-energy (B+ crucial measurement): powermetrics on-chip counters track wall power at stable ratio but account for only 44% — Apple power numbers are partial-system, workload-dependent ratio — measurement honesty for macpower evidence
154. arxiv 2407.11611 energy footprint primer (B): powermetrics methodology, sample-size statistics reference
155. arxiv 2502.05317 Apple M-series HPC (B): powermetrics first-party measurement usage — reference
156. doi 10.1109/icict55905.2022.00028 IRQ co-scheduling (B): hardware interrupts degrade GPU workload performance; separation helps — server-tuning domain
157. doi 10.1109/ancs.2019.8901874 irqbalance tail latency (B): dedicated-core IRQ affinity reduces disturbance — workload-specific, non-automated correctly

## Wave 17 additions (2026-12-23)

158. SC25W 3731599.3767537 page reclamation assessment (B+): MGLRU/2QLRU throughput comparison under memory constraints — reclamation tuning workload-dependent
159. doi 10.1109/iiswc63097.2024.00033 MG-LRU variability (B): high variation across identical executions — supports non-automation
160. SIGOPS 2026 A2 MGLRU active aging (B+): generational reclaim imbalance at production scale — kernel internals
161. eunomia bpf-gpu-server (B+): kernel-owned networking no latency benefit; Nagle disable 17x token-gap tail; GPU slots 15x completion tail — engine-owned, methodology reference
162. hellomatik distributed-llama Pi5 cluster (C+): co-located telemetry costs +5.18% decode on bandwidth-bound devices — observability tax measurement-hygiene evidence

## Wave 18 additions (2026-12-23)

163. sovereignbrah/gb10-inference-wiki 13-clocks-thermal-power (B curated): CRITICAL — nvidia-smi GPU temp reads 7-17C BELOW hottest ACPI thermal zone on GB10; SoC zone is binding constraint; resident-idle models raise thermal pressure measurably (throughput doubled after unloading) — bench/doctor thermal coverage candidate
164. NVIDIA forum 348760 griffith.mark thermal posts (C+ measured): zone4 SoC 15-20C above GPU die, 92C kill threshold behavior — corroborating detail
165. christopherowen/dgx-spark-fan-control validation (C): RPM observation methodology — fan control remains prohibited
166. openbenchmarking Core Ultra memory channels (C+): llama.cpp CPU dual 0.9 vs single 0.33 tok/s — channel population advisory, hardware-fixed
167. storagereview DRAM channels AI inference (C+): server DDR5 channel scaling for CPU inference — same
168. doi 10.1145/3777884.3796988 SPEC SERT memory config (B): server efficiency up to 3.4x lower single-channel — certification domain
169. arxiv 2605.08725 DDR5 sub-channels (B): single sub-channel DDR5-4800 below DDR4-3200 effective — memory configuration reference

## Validation note

- bench thermal coverage VALIDATED: hottest_thermal_c() already reads /sys/class/thermal/thermal_zone*/temp — the GB10 SoC-zone constraint (163, 164) is already captured, not just nvidia-smi die temperature.

## Wave 19 additions — the gb10-inference-wiki deep source (2026-12-23)

170. sovereignbrah/gb10-inference-wiki science/core.md (A-tier curated, source-checked fleet-measured): MAJOR cross-validation payload —
    - nvidia-smi -lgc is the ONLY host clock lever on GB10; -pl power limiting is N/A — validates project using clock ceilings not power caps on GB10
    - clock cap measured for heat/throttling not speed: 2200 MHz costs cold prefill -3.0%, decode -4.9-6.4% within rep spread, peak GPU 88→78C — DIRECT cross-validation of project's 2200 MHz default
    - DRAM 273 GB/s nominal never achieved; decode ruler 230-245 effective; L2 24MB requires probe rotation >L2 — measurement methodology
    - pinned allocations invisible to OOM killer/cgroups/docker — validates UMA guard
    - ConnectX one function 108-112 Gb/s, both 196; no GDR — confirms fabric model
    - serving-lane memory rules: 8 GiB MemAvailable before start, 5 GiB warm floor, one memory variable per boot — operational guidance layer above OS tuning
    - verification pipeline: 976 claims confirmed, 371 corrected, 13 refuted — methodology gold standard

## Wave 20 additions (2026-12-23)

171. trevtravtrev/sparktuner (B- measured, NOTE: unrelated same-name project): X925 @3000 — hottest zone 84→67C with IDENTICAL benchmark scores and 8-12% less energy (2x GB10 agentic sweep); E-core migration below 2808 costs 0-4.5% — DIRECT cross-validation of project's CPU 3000 MHz default
172. Enntity/sparkgov (C+): claims static schedutil causes inter-step wakeup stalls during 20-30ms GPU decode waits; dynamic governor daemon switches performance on GPU activity — WATCH ITEM: tension with project's static schedutil choice, single-author, daemon complexity out of scope
173. shawnbot.org dgx-spark-thermal-control (B-): root cause — nv-cpu-governor.service pins performance at boot (idle TSOC 82C); fan curve driven primarily by GPU temp so GPU downclocking can starve shared-heatsink CPU cooling; confirms -pl N/A on GB10 — system-interaction evidence
174. arxiv 2609.27926 Joule Point ELF (B+): 5500-row measured sweep dataset; power cap primary actuator, clock lock below cap floor — methodology reference
175. PierpaoloPernici gist RTX 5090 tok/s/W (C+): q27/ninfer decode power sweep methodology, sub-0.1% repeatability — measurement reference

## Wave 21 additions (2026-12-23)

176. 1bit.gg kernel page (B measured): AMD PerfOpt A/B prefill +22% (364→446 pp512), decode unchanged, output byte-identical — validates doctor PerfOpt read-only advisory (kernel-version-dependent)
177. kyuz0/amd-strix-halo-toolboxes issue 45 (B-): kernel 6.18.4 breaks older ROCm compat; linux-firmware 20251125 breaks everything — validates amdmem kernel-version enforcement
178. lxe/inference-optimization slow-pcie-slot (C+): chipset x4 GPU 3.3-3.5 GB/s vs CPU-wired 12.7; engine measures link at startup — validates doctor PCIe degradation reporting
179. ariaki.me PCIe model load (C): x16 vs x4 loading only 2.6x not paper 15.75x — load pipeline not purely bandwidth-bound
180. doi 10.1145/3789240.3829130 TurboBus (B): PCIe bandwidth pooling serverless TTFT -17-25% — datacenter research, off-scope

## Wave 22 additions (2026-12-23)

181. Moayad717/tell-the-kernel (B+ paper + data): mmap'd inference memory cliff — losing 6-9% of needed memory removes 70-90% decode speed; MGLRU two-group eviction reproduces; engine mlock-ordering fix 1.6-1.9x — MAJOR support for memory-floor diagnostics; fix is engine-owned
182. arxiv 2608.12103 kernel-managed MoE tiering (B): MGLRU reclaim amplification measured at low capacity — supports watermark/MemAvailable doctor diagnostics
183. LMCache issue 1445 (C): GPU pinned memory + hugepages poor combo; allocation speedups but transfer mixed — engine-owned
184. sessionize pytorch hugepages poster (C): 1-6% TTFT improvement with setup cost — engine-owned marginal
185. arxiv 2509.18886 TDX inference (B): TEE hugepage overhead 3-5% — datacenter off-scope

## Wave 23 additions (2026-12-23)

186. doi 10.1145/3629526.3645053 NVMe scheduler characterization (B): bfq/mq-deadline/kyber overhead vs none microbenchmarks — workload-dependent, no inference-specific promotion
187. doi 10.1145/3629527.3651416 kyber config exploration (B): scheduler parameter space study — no actionable promotion
188. kimono-oyaji Arc B580 part 3 (C+ measured): driver update made card 3.3x faster; decode/prefill/power per model size — supports Intel driver-recency advisory + efficiency evidence base
189. craftrigs 23-GPU tok/s/W ranking (C): B580 0.118 tok/s/W, idle 8W — efficiency-first bench validation data
190. tokenbenchlog Arc B580 (C): source-graded measurement compilation; Vulkan no-FA 70.14 tok/s — reference

## Wave 24 additions (2026-12-23)

191. neoxis.ai gpu-server-burn-in (C+ measured, NVIDIA docs cited): persistence OFF leaves headless GPUs stuck P0 ~90W each idle; persistence ON settles P8 ~35W — 440W/8 cards; Ubuntu nvidia-persistenced starts with --no-persistence-mode — INTEGRATION CANDIDATE: doctor idle-waste diagnostic on nvidia-pcie
192. arxiv 2605.23918 Model Parking Tax (B): VRAM allocation raises idle GPU power dose-response on H100/A100/L40S/B200 — idle power accounting evidence
193. llama.cpp PR 1556 (B maintainer ggerganov): MAP_POPULATE on NUMA worst case; numa_balancing makes inference worse — engine-owned, validates read-only NUMA diagnostics
194. llama.cpp discussion 19102 (C+): multi-NUMA playbook, --numa distribute, interleave guidance — engine-owned advisory
195. arxiv 2611.07105 NUMA-Torch (B): compiler-driven NUMA prefill, interleave 1.08x — engine-owned research
196. Neoxis cross-check: persistence daemon already a project recommendation target — no integration gap found (ledger note)

## Wave 25 additions (2026-12-23)

197. omlx issue 5996 (B- deep kernel analysis): wired limit + near-residency causes 5x decode drop; non-resident buffers cost 4ms/command buffer — VALIDATES macgpu headroom requirement with mechanism
198. ollama PR 19527 (B vendor-adjacent docs): official iogpu.wired_limit_mb documentation with measured 24GB table; caveats match project (resets at reboot, 0 restores, headroom) — cross-system macgpu validation
199. marianposaceanu wired-memory benchmark (C+): sweep methodology, 0-baseline — measurement reference
200. turboquant m5-max-stress-test (C+): default 75% working-set limit causes allocation HANGS at long context; >90% risks kernel panics under sustained load — SAFETY BOUND evidence for macgpu headroom
201. baker27727/ds4-8gb-cpu evidence-register E-010 (B- controlled A/B, self-graded STRONG-HISTORICAL): swappiness 100 beats 10 by 9.1% decode latency on mmap CPU inference — zram absorbs anonymous instead of evicting model pages; unreproduced single-system, validates read-only stance
202. doi 10.1109/icaiic68212.2026.11454159 (B): DRAM page-cache capacity is primary mmap inference bottleneck not I/O interface — supports memory diagnostics

## Wave 26 additions (2026-12-23)

203. aic5/face-hugger-fan-dgx-spark (C+ measured): external fan lowers PEAK temps -10-15C but averages +1.3-1.8C — measurement nuance: thermal control shows in peaks/variance not means; hardware mod out of scope
204. stepankandrushin/dgx-spark-cooling (C+ measured): 2200 MHz cap cross-validated AGAIN; fan floor hardware — out of scope per fan-control prohibition
205. tenhkspark/dgx-spark-tuning (B- 4-node measured): cluster config record; 64KiB-page kernel required for 1M context; driver frozen for security — operational reference
206. ignasivt/strix-halo-guide (C+ measured): llama.cpp b8460 +25% MoE Vulkan; RADV beats AMDVLK universally now — engine-owned; validates global-ROC-env prohibition
207. howquant strix-halo guide (C+ measured): ROCm vs Vulkan decision matrix with MTP — engine-owned advisory

## Wave 27 additions (2026-12-23)

209. doi 10.1145/3546591.3547532 Intel Thread Director evaluation (B academic): TD hardware hints vs ML schedulers — generic CPU research, no inference-specific action
210. uu.diva-portal hybrid prefetch thesis (B): P/E core thread count dominates placement — engine threading owned
211. saltstice.com ryzen-ai-npu-linux (C+ measured): xrt-smi pmode performance 3x NPU speedup same energy — NPU-scope, outside project GPU focus; noted for future
212. hpenedones.me ryzen-ai-npu-llms (C+ measured): NPU LLM benchmarks small models — engine/runtime scope
213. amd/gaia npu docs (B vendor): amdxdna driver requirements — reference

## Wave 28 additions (2026-12-23) — wiki deep-reads

214. wiki-11-memory-on-unified-memory (A- 48 graded rows): host baseline ~12 GiB consumed outside engine accounting; mem-fraction 0.95 catastrophic OOM vs 0.90 safe; KV cost per token measured — validates OS-overhead modeling + memory discipline
215. wiki-13-clocks-thermal-power (A- 81 graded rows): DEFINITIVE 2200-cap dataset — decode -6.4% inside stock rep spread, prefill -3.0%, GPU rail -27-36%, throttle time stock +0.9-1.8s vs ZERO capped, temp 88→78C; live cap mid-prefill cuts -9C within 30s; elevated MIN clock (300,2200) costs decode with no thermal gain — validates project's 0-floor cap design AND first-request-after-lock dip is a known measurement artifact
216. wiki-03-inter-spark-communication (A- 52 graded rows): NCCL_CUMEM/subnet-routing init requirements — engine env scope; TP scaling measurements — engine scope; RoCE fabric data confirms fabric model

## Wave 29 additions (2026-12-23)

217. usenix atc22 CBMM (B+): memory compaction soft page faults 25ms every 100ms under some workloads — tail-latency mechanism
218. doi 10.5120/ijca0d863fc2cc22 THP formal analysis (B+ measured): THP always — Redis throughput -14.5%, P99 +492%, RSS +49.7%; OLTP P99.9 +396%; RT deadline misses 6x; madvise preserves OLAP +18% with only +12% tail — STRONG validation of THP madvise-over-always experimental caution
219. usenix atc20 superpage management (B): khugepaged compaction invocation mechanism — reference
220. mcitjournal frequency-cap CPU inference study (B- measured): frequency caps preserve 91-99.5% token generation with 21-27% package energy savings across Intel/AMD — cross-validates CPU-cap value proposition
221. arxiv 2507.02135 mobile DVFS governors (B): governor/frequency pinning analysis for LLM inference — mobile-scope, methodology reference

## Wave 30 additions (2026-12-23)

222. bigiron.cc zswap-vs-zram-measured (B- controlled): compressible both far beat SSD; lz4 speed vs zstd capacity; incompressible zswap trap slower than plain swap; zram NOT cgroup-charged — validates zram/zswap read-only stance
223. chrisdown.name zswap-zram-myths (B+ kernel memory maintainer): failure modes diverge under pressure — authoritative reference
224. omacom/omarchy PR 20033 (B- measured 2 systems): zram=ram+zstd death spiral 600-923ms freezes on Strix Halo and Arc; cap 8GiB lzo-rle fix — cross-system zram-sizing evidence, validates read-only stance
225. escholarship Perlmutter pJ/bit (B+): PCIe GPU active tax ~50W uncore wake from idle — measurement infrastructure reference
226. foci.uw.edu cal23-gpupower (B+ datacenter measured): memory-bound workloads lose only 1.6% at fixed low frequency; peak power -20% avg — datacenter cross-validation of clock-cap approach

## Wave 31 additions (2026-12-23)

227. doi 10.1109/icpads60453.2023.00327 PMR (B academic): adaptive watermark configuration reduces P99 latency up to 92% — mechanism support for memory-floor tuning
228. linux-kernel tunable watermark thread (B kernel devs): larger watermark delta eliminates direct reclaim stalls — validates memory target min-free approach
229. zenodo 20112033 STAP (B-): semantic tensor-aware paging kernel patch 7.5x P99 — kernel-patch research, out of scope, direction signal

## Wave 32 additions (2026-12-23)

230. doi 10.1109/sc41406.2024.00028 (B+ SC24, 97 citations): NVIDIA built-in power sensor internals — A100/H100 only 25% of runtime sampled, drastic energy under/overestimation; mitigations -35% error — CRITICAL measurement caveat for tok/s/W reporting
231. doi 10.1145/3177754 RAPL in Action (B+): RAPL highly correlated with plug power, negligible overhead; counter overflow ~60s under load requires polling — CPU power measurement validation
232. dl.acm.org 2989081.2989088 DRAM RAPL validation (B): DRAM RAPL constant offset, weak when idle or iGPU active — measurement caveat
233. publications.rwth-aachen 959647 (B): reading GPU power sensors CAUSES clock throttling — observer-effect evidence; bench polling cost is real
234. hotcarbon 2026 paper-46 — DUPLICATE of #90 (dedupe note)

## Wave 33 additions (2026-12-23)

235. shawnbot.org gb10-display-carveout-reclaim (B- thorough): 2046 MiB display reserve reclaim techniques analyzed — kernel reclaim needs PATCHED nvidia driver (prohibited territory); DRM-buffer path CUDA-allocatable at reduced bandwidth; author says "not enough for primetime", zero replication — CORRECTLY EXCLUDED, validates project not attempting it
236. MiaAI-Lab display-reserve.md (B- measured): DRM dumb buffer backing CPU row cache; uncached reads ~1 GB/s vs 28 GB/s — engine-scope custom allocator
237. forums.developer.nvidia.com 384621 jontaylor ram-reclaim (C self-reported): MemTotal +2046 MiB via patched driver — below bar, prohibited mechanism
238. proceedings.mlr.press v306 PinTok (B MLSys): isolcpus+nohz_full+rcu_nocbs+irqaffinity pinning for tokenizers — boot-param invasive, serving-scope, validates not automating
239. doi 10.1109/tc.2022.3187351 osnoise (B): OS noise measurement methodology rtla — measurement reference

## Wave 34 additions (2026-12-23)

240. phoronix.com ryzen-9950x-amd-pstate (C+ 111 benchmarks): EPP/governor choices flat performance on desktop, powersave+balance_performance lowest power — validates cppcepp experimental tier (marginal desktop effect)
241. doi 10.3390/computers15080483 gpu-passthrough-comparison (B): exclusive-GPU inference throughput effectively independent of virtualization platform — neutral for docker service-reduction target
242. jurnal.itscience 6794 docker gpu passthrough (C): small docker overhead on matmul — reference
243. mdpi 2076-3417/13/21/11654 container deep learning analysis (B-): container effect characterization — reference

## Wave 35 additions (2026-12-23)

244. cs.jhu.edu yawn cpuidle governor (B academic): menu governor ignores network arrival rate — exit latency worsens tail latency up to 40% P99 memcached — mechanism reference, serving-scope
245. tu-dresden powernightmares (B): c-state selection heuristics analysis — reference
246. phoronix amd-ryzen9-ddr5-ecc (C+ 242 benchmarks): ECC on/off no measurable geomean difference — hardware context
247. phoronix amd-ryzen-ecc-ddr5-5200 (C+ 120 benchmarks): llama.cpp/llamafile 4-6% faster with DDR5-5200 vs 4800 — memory speed matters for inference, hardware not tunable
248. doi 10.1109/hpca68181.2026.11408447 ASPA (B): DDR5 parity bandwidth 25% overhead reallocation research — reference

## Wave 36 additions (2026-12-23)

249. csdl ieee sc-w 122100a167 GB10 4-node edge cluster (B+ directly on-platform!): decode memory-bandwidth bound 0.69-0.86 of roofline; TP over RDMA ACCELERATES decode up to 2.5x — reverse of datacenter trade-off; link bandwidth not bottleneck — key multi-node GB10 evidence
250. arxiv 2507.14392 comm patterns distributed inference (B): TPOT degrades badly inter-node decode (communication-bound) — validates single-node preference
251. dl.acm.org 3786335.3813165 NVRAR (B): NVLink-aware TP 1.86x over NCCL — datacenter engine scope
252. chipsandcheese strix-halo-memory-subsystem (B+ deep hardware analysis): 16 memory controllers, cross-CCX latency 100-120ns — hardware characterization reference
253. chipsandcheese infinity-cache-strix-halo (B+): Infinity Cache memory-side cache behavior — hardware reference
254. chipsandcheese chiplet-apu-strix-halo (B+): 123ns DRAM latency, 175GB/s+ CPU bandwidth — hardware reference

## Wave 37 additions (2026-12-23) — target matrix: wifi/services

255. people.csail.mit.edu wireless_psm (B measured): PSM on inflates initial RTTs to 100ms vs 5ms — VALIDATES wifi-power explicit opt-in-only rule
256. scale.eecs.berkeley wireless_psm-winet05 (B measured): same PSM latency inflation, bounded-slowdown mitigation — confirms opt-in design
257. dl.acm.org 10.1007/978-3-540-30582-8_5 802.11 PSM experiments (B): throughput/response-time energy tradeoff measurements — reference
258. kilabit.info reducing-idle-services (C measured): socket-activation service reduction memory/boot measurements — services-target context: modest benefits, matches opt-in presentation
259. she-devel ELC systemd embedded (B-): minimal systemd build memory analysis — embedded scope reference

## Wave 38 additions (2026-12-23) — target matrix: kdump + apple power

260. static.sched.com kdump-memory-usage devconf (B Red Hat): crashkernel pre-reserves memory for capture kernel — mechanism of cost
261. awh.hu almalinux kdump recovery (C measured): 256MB reserved on 2GB machine — kdump real memory cost evidence, validates non-default separate target
262. access.redhat.com 100413 (A vendor): kdump performance impact statement — reference
263. jeffgeerling.com m4-mac-mini-efficiency (C+ measured): M4 mini idle 3-4W total system, HPL 6.74 Gflops/W — Apple efficiency baseline
264. geerlingguy/ai-benchmarks issue 2 (C+ measured): llama3.2 3b 41 tok/s at 31.4W peak on M4 mini GPU; 10GbE costs measurable idle watts — Apple inference power reference

## Wave 39 additions (2026-12-23)

265. ollama issue 16020 (B- detailed reproduction): ReBAR multi-GPU auto-context spills weights to sysmem fallback — 18→0.9 tok/s collapse — engine-owned but validates doctor memory-pressure warning value
266. irst-institute t2-egpu-paper (C measured): Intel Mac T2 eGPU MMIO — exotic, Intel Macs not tuning targets, reference only
267. rfjakob/earlyoom (B widely-deployed): userspace OOM prevention design, MemAvailable semantics — oom-target evidence base
268. hakavlad/nohang (C+): PSI-based userspace OOM prevention — oom-target context
269. doi 10.1145/3361525.3361534 user-assisted OOM killer (B academic): kernel OOM limitations under inference-like pressure — supports oom experimental tier

## Wave 40 additions (2026-12-23)

270. arxiv 2605.11999 Illusion of Power Capping in LLM Decode (B+ phase-aware, H200, 10-20 reps): power capping ENTIRELY INEFFECTIVE for memory-bound decode energy; NVML energy counters unreliable <200ms — INTEGRATION CANDIDATE: power-target copy should reflect decode-phase ineffectiveness
271. arxiv 2605.23918 full read (B+): CUDA CONTEXT creation alone raises idle power (boost-on-context 121.7 vs 71.8W H100); VRAM allocation itself <1W — parking tax is the context not the memory (extends #192)
272. arxiv 2007.09822 UVMBench (B): oversubscription 2-3x streaming slowdown, >100x thrashing — validates never-oversubscribe doctor guidance
273. link.springer 10.1007/s11227-019-02966-8 UM oversubscription evaluation (B): prefetching mitigates page-fault cost — engine-scope reference
274. research.spec.org icpe2022 UVM oversubscription implications (B): characterization + suggestions — reference

## Wave 41 additions (2026-12-23)

275. docs.nvidia.com dgx-spark-release-notes (A vendor): kernel 7.0 memory management improvements, July 2026 OOM-handling enhancement for unified memory, multi-Spark regression fix in 7.4 — vendor baseline evolution evidence
276. docs.nvidia.com dgx-os-7-release-notes (A vendor): DGX OS 7.6 kernel/driver version matrix — reference
277. forums.developer.nvidia.com 348760 griffith.mark (C+ detailed): loaded-but-idle models raise thermal floor; zone4 SoC sensor 15-20C above GPU die is binding constraint; concurrency reduction insufficient — validates thermal-zone doctor analysis + parked-model cost
278. forums.developer.nvidia.com 365302 fan placement testing (C): front-facing external fan 6-9C better than bottom — placement guidance, hardware scope
279. storagereview dgx-spark-thermal-test (B- systematic): vLLM prefill/decode-heavy thermal methodology across OEM designs — measurement reference

## Wave 42 additions (2026-12-23)

280. arxiv 2501.08219 (B+ controlled A100 DVFS): decode insensitive to SM frequency — clock cut 2842→180 MHz saves 42% energy with only 1-6% latency increase — KEY academic validation of clock-cap value proposition
281. arxiv 2512.22066 SRAM-frequency tradeoffs (B): decode latency unaffected above 400MHz — confirms mechanism
282. ieee-dataport kubernetes-cpu-limits-inference (B- 50-run dataset): llama.cpp decode throughput vs cgroup CPU limits, quota-verified methodology — measurement reference
283. adgonzalez2018 OS_LLM PSI-gated admission (B): static cgroup limits cause 20-40x p95 degradation; PSI-aware admission 6.8x better — validates NOT imposing static resource limits on inference
284. anshul-kumar golgi overcommitment (B): CFS bandwidth throttling mechanism, period-boundary dead time — mechanism reference

## Wave 43 additions (2026-12-23)

285. evanwtf/local-llm dgx-spark-nvme-coalescing (C+ rigorous A/B 6 arms): NVIDIA's nvidia-nvme-interrupt-coalescing.service makes QD1 4K random reads 3.7x SLOWER (197.6 vs 53.5µs p50) — service masked by operator — INTEGRATION CANDIDATE: GB10 storage experimental target or doctor advisory (reversible, bounded; single-operator below promotion bar)
286. forums.developer.nvidia.com 389603 nvme substitution (C measured): stock Micron QLC p50 137µs vs Corsair TLC 82µs random reads; drives run Gen4 x4 — hardware context for storage workload
287. lkml audit speedup patch (B kernel): audit-disabled syscall overhead eliminated by fast path — historical reference
288. yangxiao.cs.ua.edu audit overhead evaluation (B academic): audit logging overhead characterization — reference
289. huichen-cs linux-auditing-overhead (B): audit adaptation analysis — reference

## Wave 44 additions (2026-12-23)

290. localllmlabs.com it-was-the-reboot (B+ rigorous control): apparent +3.4% update improvement was REBOOT effect — kernel-only update with reboot held constant: +0.33% = nothing — CRITICAL measurement-trap evidence: before/after spanning a reboot is confounded — INTEGRATION CANDIDATE: bench/doctor methodology note
291. localllmlabs.com dgx-spark-update-3-percent (B-): original measurement, six-components-changed attribution impossible — methodological honesty reference
292. forums.developer.nvidia.com 592382 multi-monitor idle (C+ multiple reports): RTX idle P0 memory-max 80W with 3 monitors vs 9W screen-off — display-driven memory clock pinning, idle waste evidence (Windows mostly; desktop Linux context)
293. forums.developer.nvidia.com 518298 triple-monitor idle (C): 2080ti 16W single → 55W triple monitor idle — same mechanism
294. forums.developer.nvidia.com 371037 driver regression report (D confounded): post-update 25 vs 60 tok/s with clock stuck 565MHz — anecdote, unresolved

## Wave 45 additions (2026-12-23)

295. docs.kernel.org multigen_lru (A): MGLRU design, runtime ABI, component switches — authoritative reference for reclaim behavior evidence chain
296. bugs.launchpad.net ubuntu 2023629 (B): MGLRU default-enabled across distros since 2023 — establishes mmap-cliff evidence applies to current kernels
297. lpc.events mglru-lpc2024 (B maintainer): MGLRU updates, tiered memory direction — reference
298. iggy.apache.org linux-tuning (B- measured): dirty writeback bursts delay fsync; byte-limits smooth writeback on 128GiB hosts — big-memory writeback trap evidence
299. maxdoubin.com dirty-ratio-analysis (B- kernel source cited): vm.dirty_ratio is % of dirtyable memory not RAM — misconception correction, writeback tuning reference

## Wave 46 additions (2026-12-23)

300. ROCm/amd-debug-tools issue 45 (B measured, re-verified): amd_iommu=off — WIDELY RECOMMENDED in Strix Halo community for inference — causes 0% hardware sleep (no s0ix residency at all); iommu=pt restores 96.5% — DECISIVE validation of project's IOMMU-weakening prohibition: hidden cost is total sleep power loss
301. CachyOS/linux-cachyos issue 972 (C+): s2idle regression kernel-version-dependent on Strix Halo — platform fragility evidence
302. strixhalo.wiki C-States guide (C): corefreq kernel-cmdline hacks for C-state access — prohibited-territory evidence of platform immaturity
303. phoronix nvidia-555-open (C+ benchmarks): open kernel modules at parity with proprietary — validates no driver-variant tuning needed
304. bismigel.dev nvdriver-comparison (C): rust reimplementation measurements — hobbyist reference

## Wave 47 additions (2026-12-23)

305. baldlawyer/strix-halo-iommu-benchmark (B+ controlled 10-boot): amd_iommu=off recovers up to +32% Vulkan prefill on dense models; decode unaffected; NOT power/clock — the community tweak's gain is REAL but bounded to prefill
306. boxwrench/REM strix-halo-iommu-npu (B+ measured): iommu=pt still costs -7.9% prefill (ATS/PASID active); NPU REQUIRES IOMMU (ENODEV without); pci=noats BREAKS amdgpu entirely; AMD PerfOpt series (Limonciello, queued kernel 7.4, on-by-default) removes cost legitimately — COMPLETE causal chain validating prohibition + doctor's PerfOpt advisory
307. thefrontierlab.ai strix-halo-tuning-part-two (C+ measured): original +37% dense-model iommu-off claim — source measurement of community recommendation
308. lhl/strix-halo-testing llm-bench (C+): amd_iommu=off 6% faster memtest reads but <2% tg — counter-evidence showing decode-null
309. sleepyquant.rest memory-compression-mlx (C+ detailed): model weights compressed/decompressed between inferences costs latency drift — mac memory-pressure mechanism evidence for macgpu headroom
310. locara.dev macos-memory-management (B- documented): memory pressure NORMAL/WARN/CRITICAL semantics, kernel thresholds — reference for mac diagnostics

## Wave 48 additions (2026-12-23)

311. lpc.events mthp-lpc2024 arm64 (B kernel): multi-sized THP benefits on arm64 +17-23% ops in kv stores — large-folio infrastructure reference
312. lists.ubuntu.com generic-64k flavour (B Canonical): 64K pages +22-24.5% throughput but 3.2-3.6x memory usage — the real trade of GB10's 64K kernel variant
313. scinet.supercomputing.org Manas GB10 network paper (B+ on-platform, extends #249): NCCL picks wrong LL128 protocol at 256KB-1MB dip; second rail only helps >64MB messages; TCP decode ~1ms vs RoCE tens of µs — fabric evidence detail
314. assets.kad8.com ByteExpress RDMA deployment (B production): RDMA parameter-fetch latency -35.7%/-43.7% P99 — datacenter scope reference
315. doi 10.1145/3651890.3672233 Meta RoCE at scale (B): production RoCE network design — reference

## Wave 49 additions (2026-12-23)

316. lkml atime measurement thread (B kernel devs): noatime vs atime ~2.3% cold-cache compile, negligible warm — validates project not touching atime
317. usenix fast17 storage variation (B+): >10% run-to-run storage variation in 25% of configs, no single root cause — measurement-methodology caution for storage benches
318. doi 10.29007/1j1p dm-crypt performance study (B): AES-XTS encryption 33% throughput cost on NVMe — security trade reference
319. blog.nyman.re luks-nvme (C+ measured): LUKS caused 90% throughput collapse on high-end NVMe RAID, kernel fix partial — encryption-cost evidence, user-choice trade

## Wave 50 additions (2026-12-23)

320. doi 10.7840/kics.2026.51.8.1692 swap-induced tail latency LLM serving (B measured): swap activity inflates p95/p99 substantially while average throughput stays flat — KEY measurement insight: throughput-only benches miss tail damage; validates swap caution
321. adgonzalez2018 OS_LLM detail (B): full read — static cgroup mismatch quantified (extends #283)
322. doi 10.1109/iccnc.2017.7876184 LinkedIn cgroup memory pitfalls (B production): page cache eviction dynamics across cgroups — reference
323. arxiv 2606.15555 service-induced congestion (B): memory-constrained serving admission control — reference
324. vweaver fastpath2013 perf overhead (B): perf monitoring can add up to 20% context-switch overhead — observer-effect measurement caution

## Wave 51 additions (2026-12-23)

325. cyberq.tw gb10 model-weights storage-path testing (B- careful multi-protocol measurement on GB10): readahead 1MB vs 128KB — sequential throughput +133% but vLLM load time UNCHANGED (deserialization-bound, 3% of drive bandwidth); single-GGUF llama.cpp loader warming 53.5→19.2s with 1MB — LOADER-DEPENDENT readahead benefit; consistent with merged decision: large readahead helps one-time load but cliffs decode steady-state
326. llama.cpp PR 7420 ggerganov direct-io measurements (B maintainer): 85GB model load — direct-io 7.3s vs mmap 20.8s vs no-mmap 46.2s — engine-owned direct-io mechanism evidence
327. docs.kernel.org psi (A): PSI some/full semantics, trigger API — authoritative reference for memory-pressure diagnostics
328. facebookmicrosites psi overview (A-): PSI design intent, cgroup integration — reference
329. kubernetes.io psi-metrics docs (B): PSI operationalized in kubelet — adoption reference

## Wave 52 additions (2026-12-23)

330. docs.kernel.org amdgpu thermal power_dpm (A): authoritative semantics of high/low/auto/manual/profile levels — amdpower mechanism grounding
331. torvalds/linux amdgpu_pm.c (B source): power_dpm implementation, profile mode clock-gating disabling — implementation reference
332. rocm.docs.amd.com amdsmi perf-determinism (A vendor): full PMFW/SMU chain for performance levels — vendor mechanism chain
333. apple-oss-distributions PowerManagement pmset.1 (A vendor source): pmset settings semantics authoritative — macpower/macheadless grounding
334. keepmacawake.com pmset-explained (B- source-cited analysis): lid-close vs idle sleep, assertion semantics AC vs battery — macheadless boundary validation

## Wave 53 additions (2026-12-23)

335. kernel.org xe_gt_freq documentation (A): xe frequency management sysfs freq0 API — intelpowercap-adjacent reference
336. torvalds/linux xe_hwmon.c (B source): PL1/PL2 hwmon implementation, pcode mailbox vs MMIO paths — implementation reference
337. lists.freedesktop.org intel-xe power1_max_interval patch (B upstream): PL1 tau exposure — reference
338. LeoRodrigues05/LLM-Frag (B- rigorous measurement chain): GGUF cold-load — mmap default 624 MB/s vs io_uring 4201 MB/s near device ceiling; fallocate single-extent matters — mmap load-path inefficiency evidence (engine-owned)
339. JustVugg/colibri issue 119 mbolt (C+): MoE expert-layout readahead geometry, co-activation packing — engine research reference

## Wave 54 additions (2026-12-23)

340. kernel.org cpufreq admin-guide (A): schedutil PELT formula, IO-wait boosting to max freq — mechanism explains mmap-streaming decode keeps CPUs boosted; RT/deadline pins max — validates schedutil design fit
341. lkml latency-multiplier thread (B kernel devs): bursty-task frequency/rate-limit interaction — reference
342. docs.nvidia.com nvml power smoothing API (A vendor): Blackwell datacenter power smoothing feature scope — reference, not consumer/GB10-applicable
343. developer.nvidia.com gb300 power smoothing blog (A vendor): grid-level synchronized workload power fluctuation problem — context for datacenter power features

## Wave 55 additions (2026-12-23)

344. omar.sg mac-studio-firmware-gpu-limiter (B- rigorous paired measurement): M3 Ultra firmware clamps GPU to 338MHz after ~3min sustained LLM load — throughput drops to 1/5-1/12, fans never exceed 70%; max fans double sustained throughput byte-identical — MAJOR mac sustained-inference evidence; fan control stays prohibited but thermal-clamp detection is a doctor candidate
345. bohemiansilicon.com m5-ultra-thermal-stress (B- systematic): M5 Ultra GPU-only 155W Heavy pressure but only -3% perf — generational improvement reference
346. blog.nikosbaxevanis three-macs placement (C+): thermal pressure vs placement measurement — mac thermal context
347. docs.kernel.org sysctl/vm compaction_proactiveness (A): non-trivial system-wide impact, latency spikes possible — validates not tuning compaction
348. lwn.net 817905 proactive compaction (B): hugepage allocation latency reduction measurements — mechanism reference

## Wave 56 additions (2026-12-23) — volume crossing

349. lwn.net 933095 zswap shrink-until-accept (B kernel): zswap stuck-state — hot pages to disk while cold stay, LRU inverted — zswap failure-mode evidence
350. lwn.net 960484 zswap lru optimization (B kernel): 7% sys CPU improvement kernel-build test — zswap evolution reference
351. linux-surface kernel e31c38e zswap second-chance (B): dynamic shrinker protection fix — swapins -64%, build time -10.3% — zswap tuning complexity evidence
352. lore-kernel zswap compression batching (B): IAA crypto batching framework — hardware-offload direction reference

## Post-500 additions (2026-12-23)

353. evanwtf/local-llm dgx-spark-nvme-coalescing full doc (B- operator decision record): mechanism detail — script writes 0x107 to NVMe feature 0x08 on Samsung/Kioxia/Micron controllers; reset value 0, Linux nvme driver never sets it; ONLY engines reading SSD while generating are affected — scope precision
354. christopherowen/spark-ds41f setup.md (C+): vendor script has disable mode; remediation = mask --now + script disable; revert = unmask + reboot — confirms vendor-provided reversible path
355. getbent.io nvme-coalescing (B- independent platform measurement): coalescing is interrupt-timing only — no write amplification/endurance impact; feature not persistent unless save flag passed; power cycle restores default — mechanism safety evidence

## FileVault/Silent Running verification (2026-12-23)

356. apple-oss-distributions PowerManagement pmconfigd.m (A vendor source): Silent Running is REAL — _clamp_silent_running/_unclamp_silent_running/isInSilentRunningMode, kIOPMGetSilentRunningInfo SMC query; DarkWake thermal emergency re-sleep mechanism confirmed — grounds the X-claim verification
357. deepwiki PowerManagement power-states analysis (B- source-derived): dark wake taxonomy (maintenance/sleep-services/server), silent running mode description — reference
358. acidanthera VirtualSMC SMCKeys.txt (B- reverse-engineered SMC docs): MSQC key "full power nap / silent run state" — SMC-level confirmation of silent-running state
359. derflounder power-nap-filevault-2 (B- long-standing documentation, 2014): FileVault key evicted at sleep → preboot lock blocks wake completion; preboot has NO thermal management; unattended machines shut down as safety — mechanism chain core
360. bigiron.cc headless-mac-mini-filevault guide (B- systematic 2026): FileVault and unattended power-loss recovery are mutually exclusive by design; pmset server hardening set — validates macheadless design and FileVault warning
361. threads.com jscalo mac-studio-fan-stuck (C+ independent reproduction, Apple employee): Mac Studio fan RPM stuck at 0 after long sleep → thermal throttle — corroborates the stuck-fan symptom chain independent of the X claim
362. coreguard.app thermal-throttling decode + metaspartan/mactop 44cf0c3 (B- empirically verified): OSThermalPressureLevel taxonomy 0-4 Nominal/Moderate/Heavy/Trapping/Sleeping verified against powermetrics — thermal_pressure=4 = Sleeping, the most severe state — the X claim uses the scale correctly

## Claim-verification wave (2026-12-23, continued)

363. macfax.com verified Mac benchmarks (A- novel methodology): Secure Enclave-signed machine-attested measurements; battery/low-power-mode/hot/busy runs EXCLUDED; medians per chip+GPU-core configuration, single-run rows labelled "one machine, not a consensus" — measurement-integrity direction the project's standards describe; confirms bandwidth+cores (not capacity) set throughput
364. hard.bargains Mac tok/s reference (B community table): pinned single model/harness for cross-machine comparison — same design principle as entry 363 and the project's single-harness philosophy
365. NVIDIA forum 378315 hard power-off at >90W sustained (B+ reproducible logged data): DGX Spark powers OFF completely — not reboot — under sustained load above ~90 W despite ~140 W rating, persisting across firmware updates; same workload with `-lgc 300,2200` completed all steps; EC cuts power with no log — reframes the clock ceiling from efficiency to crash prevention on affected units; product integration: gpuclk 2200 benefit line now carries the mitigation
366. KIPS paper mmap vs read() loading under memory constraint (B+ academic, controlled cgroup limits): mmap loading jumps 2.22x stepwise when page cache falls below model size; partial offload inverts the ranking (read() OOMs, mmap survives); authors conclude no single optimal default exists — validates read-only memory-tuning stance
367. kubernetes.io swap tuning deep-dive (B official project blog): swappiness=90 trades file cache for proactive anonymous-memory swap at significant sustained iowait cost — reinforces read-only swappiness/zswap stance; the parameter trades resources, never free performance

## Apple memory + GB10 networking wave (2026-12-24)

368. sleepyquant.rest memory compression on MLX M1 Max (B-/C+ mechanistic, production observation): 19.69 GB compressor footprint on 64 GB serving a 35 GB model — cold model-weight pages compressed means every inference pays decompression before Metal can use them; compression is the signal not the problem — product integration: doctor notes the mechanism above 4 GiB compressor footprint
369. searoom.app macOS memory pressure controlled test (B): 8 GiB resident allocation raised working set only 3.75 GB — compressor absorbed the rest, swap zero, kernel normal — compression absorbing allocations is healthy design; scopes entry 368's warning to inference-resident workloads; free-memory collapse is cache reclaim, not emergency
370. SCinet paper 4x GB10 distributed inference network behaviour (A-/B+ 110 measurement cells): decode is small-message LATENCY-bound not bandwidth-bound; RoCE vs TCP end-to-end token latency 2.0-7.1x; ZERO congestion on factory-default switch in all cells — no fabric tuning needed at this scale; NCCL LL128 mis-selection at 256 KB-1 MB is engine-owned — validates not automating network tuning

## Intel Mesa + NUMA verification wave (2026-12-24)

371. llama.cpp discussion 27777 Mesa 26.0→26.1 doubles Vulkan decode on Arc B580 (B+ controlled same-machine A/B): ~30→~67 tok/s swapping only the Mesa driver, kernel irrelevant — doctor now advises checking Mesa version first; driver upgrades user-owned
372. covfefe.au Arc B580 SYCL vs Vulkan (B raw data published): SYCL generation 1.9-3.5x faster than Vulkan across models; backend engine-owned but the gap is large enough to verify before blaming hardware — now in doctor intel guidance
373. VT thesis NUMA access patterns (B academic, 10-trial): different-node access 48% worse bandwidth in microbenchmarks yet end-to-end inference differences ~0.7% — microbenchmark penalties do not transfer proportionally; validates read-only NUMA stance
374. arxiv 2610.28620 synchronization dominates NUMA placement (B+ academic): even perfect per-node weight placement leaves half the bandwidth unused — synchronization is the binding constraint; NUMA pinning automation would chase the wrong bottleneck

## PCIe power-cap + Strix Halo wave (2026-12-24)

375. jesserweigel RTX 5090 power limit cannot reach inference (A-/B+ exemplary methodology — 80 measurements, bootstrap CIs, positive+negative controls): hungriest workload draws 362 W mean, 26 W below the LOWEST settable 400 W cap; no workload spent more than 3.7% of time at the floor — the cap is INERT for single-card inference; doctor now carries this for RTX 50
376. GRUENCY two RTX 5090s energy measurement (B+ DC power, raw CSV): joules-per-token by model/parallelism/agents — two-instances beats split for MoE efficiency; optimal agent count model-specific; validates split-mode advisory
377. ddifofeu Strix Halo guide update (B, self-correcting): 512 MiB BIOS + corrected large-GTT stack now the measured best (198.53/17.34 tok/s pp/tg on ~100 GiB model, faster than ROCm same commit) — continued independent corroboration of the amdmem promotion

## Containers + memory-bandwidth wave (2026-12-24)

378. ICCS 2026 Containers Are Almost Free (A-/B+ peer-reviewed, 8-GPU, EDP metric): Docker overhead on AI workloads 0.03% — negligible; KVM costs 21.22% performance/23.14% EDP; optimal power caps differ between hypervisors — doctor now notes this when docker is active; validates docker target as hardening-motivated never performance-motivated
379. dev.to DDR5 speed vs inference (C+/B- controlled RAM sweep): 4800→6000 MT/s = +20-23% generation on CPU-offloaded inference; 4-DIMM configs often can't reach XMP — capacity vs speed trade; firmware/purchase-owned, advisory only
380. llama.cpp discussion 19037 dual-Xeon scaling wall (B detailed measurements): double the memory channels yields 15% decode speedup; bandwidth efficiency falls 64%→35% of peak even with numactl — independent corroboration of entry 374 synchronisation-dominates-placement
381. Zenodo Price of Fitting (B+ pre-committed protocol, 132 trials): pre-registration-style measurement methodology for consumer LLM hardware — methodological reference for the validation pathway

## Offload-cliff + kernel-memory wave (2026-12-24)

382. KTH thesis RTX 5060 long-context profiling (B+ academic, Nsight timelines): capacity limit is prefill latency divergence not OOM under WDDM paging; 3 layers offloaded costs a third of decode; near-total offload 84-88% for 2.54x context — quantifies the offload cliff; now in doctor PCIe guidance
383. Zenodo edge-of-VRAM floor-and-ceiling (B+ pinned engines, raw rows): engines tie when models fit but diverge dramatically at the boundary — at the edge engine choice dominates everything
384. LKML THP alignment fix (B+ maintainer validation): kernel 6.6.0 caused 11-32x worse transformer inference from THP-alignment fragmentation; fixed upstream — a kernel-version landmine, mostly historical now
385. glibc 2MB mTHP default on AArch64 (B+ upstream decision, measured): upstream enables mTHP by default on ARM64 citing consistent low-variance gains — positive evidence for the THP experimental base on GB10's architecture, though via malloc design not the global switch

## Apple wired-limit failure-mode + noise-methodology wave (2026-12-24)

386. omlx issue 5996 residency collapse (B+ sampling evidence, reproducible): wired working set near physical capacity collapses decode ~5x — buffers page on every token; releasing the limit recovered 13→68 tok/s immediately — the quantified failure mode of GPU memory oversubscription; macgpu caution now carries it; documented per contradicting-evidence duty
387. ollama PR 19527 measured wired-limit benefit (B official engine docs): 24 GB Mac 27B model — raising the ceiling restores 100% GPU residency at higher context — positive counterpart to entry 386
388. masterfabric production bench (B-/C+ production): 11→23 tok/s from the ceiling raise on Mac mini M4; pitfall documented — lowering context/KV-quant BEFORE raising the ceiling caused Metal OOM, ordering matters
389. gb10-wiki noise bands (A-/B+ graded curation): boot-to-boot noise ~8-11% dwarfs in-boot run-to-run <2%; decision rule — decode effects below ~8% need repeated boots per arm; noise_note now honestly scopes itself as within-session only

## CPU frequency/idle wave (2026-12-24)

390. omarchy PR 17264 GB10 idle/governor measurements (B+ measured tables, GB10-specific): real idle-state exits cost ~300us+ regardless of ACPI claims; schedutil ramped a fixed chunk 18.2ms vs 6.4ms on performance — NVIDIA's own Spark power profile uses performance on AC; corroborates the sparkgov watch item, resolving it toward "ramp latency real"; ceiling remains orthogonal — doctor note added
391. ardecode TTFT governor doubling (B controlled A/B): TTFT 84→167ms performance→powersave, decode unmoved — phase-dependent CPU sensitivity
392. eunomia eBPF CPU-noise measurement (B, 51k launches): preemption penalty real (15.3ms median) but hits only 0.1% of launches; 97.6% of tail outliers application-caused — scheduler preemption is rarely the bottleneck; the real frequency effect is ramping not preemption

## Idle-power + mmap-cliff wave (2026-12-24)

393. arxiv 2605.23918 Model Parking Tax (A- production telemetry 335k samples + 4-architecture controlled): idle cost is the CUDA context holding clocks at full speed (26-67 W/GPU) not resident weights — VRAM effect unmeasurable; CUDA_DISABLE_PERF_BOOST recovers 95-100% with no measured penalty — the biggest measured idle lever in the ledger; PCIe guidance now carries it
394. ollama PR 19788 keep-alive idle power (B 4 board types measured): independent replication — loaded model holds P0 at 0% utilisation, unloading returns within 2 W of baseline
395. Moayad717 memory cliff of mmap'd inference (B+ six models, tools published): THE CLIFF QUANTIFIED — losing 6-9% of needed memory removes 70-90% of decode speed; LRU eviction fights sequential decode order, reading 1.7-3.3x more per token than missing; "just barely doesn't fit" is the worst case

## Memory-encryption + IOMMU wave (2026-12-24)

396. SC25/ACM TEE performance genome alignment (B+ peer-reviewed): memory bandwidth drops up to ~50% with SEV+SME; SME alone 10.4% workload overhead — transparent memory encryption is a direct tax on bandwidth-bound decode; detection not reliable cross-distro, evidence logged
397. SOSP24 strict-mode IOMMU cost (A- peer-reviewed): strict mode forces IOTLB invalidation per unmap, ~400ns+ walk per hugepage — real cost but for network-churn patterns; GPU inference's large persistent mappings make it mostly orthogonal — context for why IOMMU weakening tempts operators yet helps inference little

## Measurement-methodology + NPU wave (2026-12-24)

398. ultrabench eleven ways the numbers lie (B+ systematic disclosure): measurement-distortion catalogue for LLM benchmarking — aligns with noise-aware verdicts and boot-to-boot drift evidence; reference for validation reports
399. oak runner-discipline cache_state honesty (B documented discipline): cache state is a measurement not a wish — unknown is honest, never retro-claimed; cold means cold OS page cache not fresh clone
400. XDNA2 NPU Linux measurements (B- multiple independent measurers): NPU wins energy not speed on vision; LLM decode early-stage (1B ~49 tok/s, 8B ~8 tok/s); data-movement-bound; concurrent NPU+GPU zero degradation measured — evidence logged, no integration per engine-scope discipline

## PCIe-width + serving-energy wave (2026-12-24)

401. transformertales PCIe lane measurements (C+ single-system): loading 22 GB model 2.95s x8 vs 2.53s x4 — no lane sensitivity since storage is the bottleneck; inference unaffected — confirms resident-decode-tolerates-narrow-link guidance
402. zenodo expert-stream PCIe bound (B+ cost model matches measurement within 2%): host-offloaded MoE expert streaming is PCIe-bound exactly as predicted — quantifies offload cost at the wire level
403. TokenPowerBench AAAI 2026 (A-/B+ peer-reviewed, six families): energy/token falls steeply batch 32→256 then flattens — batching is the dominant serving energy lever, engine-owned but reference-grade
404. arxiv 2601.22076 Where Do the Joules Go (A-/B+ production-grade): energy/token differs 2.1x by task type at max batch; steady-state is the honest denominator — single-request energy numbers meaningless without batch context
405. BEAM MLSys 2026 (A-/B+ peer-reviewed): SLO-aware DVFS used 49% of vanilla vLLM energy — intelligent frequency scaling beats static caps in datacenter serving; static caps are the home-user approximation of a richer design space

## GB10 memory-protection wave (2026-12-24)

406. zenodo 24239250 CUDA memory invisible to cgroup accounting (A-/B+ controlled + two real freezes): cudaMalloc inside a 4 GiB container succeeds with 0.1 GiB charged while MemAvailable drops 8.74 — MemoryMax/container limits/OOM killer CANNOT protect GB10 from CUDA workloads; validates the watchdog-reads-MemAvailable design; doctor now explains the mechanism
407. evanwtf OOM incident post-mortem (B+ real incident measured): earlyoom ANDed memory+swap thresholds never fired because swap stayed 91% free while unswappable device memory exhausted RAM — the exact hole in default threshold semantics; memory-only policy exists for this reason
408. tenhkspark 4-node 1M-context ring (B three runs within 0.5%): 64 KiB kernel pages required for 1M context; clock floor raises resting temperature — floor-cost consistent with 0-floor design
409. yoyo-sama + trevtravtrev independent cap corroboration (C+/B-): crashes are over-current protection from 14→85 W spikes not thermal (consistent with 365); 2200 cap cost 1% decode/3.9% prefill; CPU cap cuts zone temps 86→56°C flat tok/s and saves 10-15 W sharing one budget with the GPU

## dmem upstream state (2026-12-24)

410. dmem cgroup controller upstream (A- maintainer blog + LKML): introduced 6.14, xe first, amdgpu 6.15, nouveau 7.3 — but NOT NVIDIA proprietary, consistent with the GB10 invisibility evidence; dmem.high soft limit in progress — on open drivers cgroup device-memory limits increasingly work; the project's dmem detection is correctly positioned for the transition

## Co-location and scheduling evidence (2026-12-24)

411. arxiv 2609.05425 CoTail (A-/B+ academic, held-out validation): unprotected nginx co-location on a serving host cut throughput 78.8%, raised TTFT 429.5% and TPOT 362.4% — the damage is CPU-side serving-stage tails before GPU submission, not slower GPU kernels; measured OS-level protections recovered up to 4.4x throughput — the strongest academic validation of the protect target's premise; blanket always-RT was inferior to measurement-guided selection, validating the project's refusal to automate RT universally

412. arxiv 2606.16106 edge-inference governors (B+ academic): DVFS governor decisions that ignore memory-clock state produce deadline-miss clustering — frequency governance must account for memory clocks, consistent with the phase-aware power guidance

413. SIGCOMM host network stack latency (A- peer-reviewed): Linux network tail latency is dominated by CPU resource management for networking, not packet processing — interrupt-tuning folklore addresses the wrong layer; context for why the project does not automate IRQ affinity

## Thunderbolt clustering and engine confirmations (2026-12-24)

414. llama.cpp discussion #32797 (B controlled ladder): 2-node RPC over USB4 was bottlenecked by the thunderbolt driver's 128us interrupt throttle (224us to 80us round trips when removed) — latency not bandwidth; -26% vs one box stock became +26% after throttle removal, direct small-tensor reads and dual-cable splitting

415. hogeheer499 USB4 cluster tuning (C+ single-operator measured): pm_qos_resume_latency_us=100 cut RTT ~600-700us to ~134us at 1.4-1.6W idle per box; MTU 9000 measured best; now reported read-only in doctor when thunderbolt-net links are present

416. arxiv 2612.03838 MiniMesh (A-/B+ academic): macOS software L3 forwarding imposes 25.9-59.1x bandwidth cliffs at 2-3 hops — multi-hop Apple Silicon clusters need direct-connect topologies

417. llama.cpp b13102 GB10 prefill (B analysis of merged upstream): MMQ stream-k cutoffs sped GB10 prefill up to 25.7% — engine-owned, confirms the upgrades-are-the-biggest-lever pattern

418. llama.cpp PR #33682 sparse flash attention q8_0 (B+ merged upstream measured): 68 to 122 tok/s decode on RTX 5090 Laptop at 128k — engine-owned scope confirmation

## Bandwidth reality and macOS residency corroboration (2026-12-24)

419. NVIDIA forum GB10 bandwidth contention (B measured): copy bandwidth drops 55-60% during active decode with an ~80-90 GB/s floor regardless of model size — contention is kernel-access-pattern driven; static weights cost only 2%; co-running bandwidth-hungry work during decode costs real throughput

420. sampooni GB10 KV-cache appendix (B+ median-of-20, published scripts): achieved streaming bandwidth is 87% of spec (236.5 GB/s), retiring the 50% effective-bandwidth haircut; decode time is two-term not single-roofline; exemplary measurement hygiene — the author retracted their own 15.6x claim when measurements contradicted it

421. mlx#4609/ollama#18744/omlx#5996 wired-residency decay (B+ multiple independent reproductions): macOS unwires GPU memory ~2s after idle and the next request re-wires gigabytes (4-5x cost); the disable_wired_collector sysctl reportedly fails on macOS 26.7; omlx#5996 independently reproduces the entry-386 residency collapse exactly (13 to 68 tok/s on release) — the existing project advisories are corroborated

## Measurement validation and reclaim-stall evidence (2026-12-24)

422. ACM sampling-interval study (A- 588 controlled runs): NVML cumulative-energy counters show stale reads below 100ms and consumer GPUs underestimate energy by a mean 95.4% at 0.5ms sampling versus integrated power — avoid unvalidated energy counters, prefer integrating power at coarse intervals; RAPL stable at 10ms+; validates the bench power-sampling design

423. KICS swap tail-latency (B+ peer-reviewed vLLM): swap activity inflates p95/p99 even when mean throughput is unaffected — tail latency is the sensitive memory-pressure signal; validates the swap diagnostics

424. NILES storage-backed inference (B+ peer-reviewed): the mechanism is read amplification of mmap'd weights not swapping, and write volume is small — the swap-wears-your-SSD folklore unsupported in this configuration

425. Avalon KFD host-reclaim stalls (C+ single-system measured): kernel compaction moving KFD-registered pages stalls every GPU queue 0.5-2.5s per event; compaction_proactiveness=0 plus watermark tuning eliminated eviction across 32 prompts; independently documented in engine repos — watch item below the cross-system bar

## KFD compaction corroboration (2026-12-24)

426. KFD compaction stalls cross-system (B+ three independent operators): LMCache production 8x MI350X cluster — 30-79s freezes, 922s eviction in 8h, vmstat correlation; Strata A/B — compaction_proactiveness=0 cut pauses 22% to 4.5%, kcompactd wakeups 685 to 7; TheRock — same mechanism hangs MES. Upgraded from watch item to cross-system evidence; integrated as read-only doctor diagnostic

427. mlx b8f99ef residency refresh (B vendor engine commit): MLX ships a residency-refresh thread working around the macOS unwiring — engine-owned mitigation confirming the OS behaviour persists

## PCIe link asymmetry and driver-landscape evidence (2026-12-24)

428. llama.cpp #15697 chipset-vs-CPU slot (B+ controlled same-card measurement): ROCm only 3.5% slower on a chipset x4 link, Vulkan 13.8% — mostly a RADV rounding artifact sending command buffers to system RAM below PCIe 3.0 x8, overridden by RADV_PERFTEST=sam; plain bandwidth only ~1.5%; link effects are driver artefacts not bandwidth

429. Infernix#45 RTX 5090 x8 vs x16 (B- measured): prefill slowed 1.76-1.99x at x8 while warm decode cost only 2-7% — asymmetric across phases; integrated as a doctor note on degraded links

430. layer-vs-tensor-parallel bench (B frozen methodology): layer split buys no decode speed; split modes respond oppositely to the link; engine-owned with no universal answer

431. nvdriver vs stock measured (B two independent comparisons): the clean-room Rust kernel module outperformed stock in 73% of RTX 4080 compute tests — kernel-module implementation differences are measurable in inference; driver replacement stays prohibited/user-owned

## December engine-frontier confirmations (2026-12-24)

432. arxiv 2612.15161 expert tiering on GB10 (B+ measured byte-identical): 188 GB MoE on 128 GB Spark at 30 tok/s via single-copy tiering and unbuffered SSD reads into registered host slots — the capacity frontier is engine innovation on OS primitives the project keeps healthy

433. arxiv 2612.13878 Myla lean-hardware MoE (B+ seven systems): CPU as first-class compute, decode keeps weights stationary — confirms the weight-stationarity invariant behind the offload-cliff entries

434. arxiv 2612.12081 Spartan sparse kernels (B+ A100/H100): block-sparse MLP lifts decode 21-57% — decode is memory-traffic-bound even in kernel-design literature; scope confirmations all

## Suspend/resume and THP tiering evidence (2026-12-24)

435. suspend/resume CUDA breakage (B multi-year multi-system): inference silently falls back to CPU after sleep — prompts 10x slower while the server still reports the GPU; recovery needs module reload or service restart; integrated as a PCIe guidance advisory (post-resume slowness is driver-state, not a tuning regression)

436. application-directed THP evidence (B+ upstream A/B): MADV_HUGEPAGE on inference buffers cuts total time 27-37%, server cache hugepages cut minor faults per request ~220k to ~3-6k — the wins are engine-directed madvise, not system-wide always, and glibc 2.43+ hugepages large allocations by default; strengthens the existing thp experimental tiering

## Hybrid-core affinity myth-check (2026-12-24)

437. llama.cpp #13079 P/E core measurements (B+ controlled cpu-mask): mixed P/E teams are barrier-bound — 2 slow cores cost 35% prefill, 6 become a 10% gain, and the comparison inverts between models; no universal affinity rule exists; validates the refusal to automate affinity

## Storage datapaths and isolation myth-check (2026-12-24)

438. ACM 25k-configuration storage study (A- systematic): io_uring achieves the lowest latency for inference small random I/O on NVMe; phase-aware I/O demands differ across training/inference; the measurements define what the OS layer must not obstruct

439. isolation myth-check (B+ controlled): isolcpus/nohz_full target microsecond-scale jitter in packet processing — three orders of magnitude below the inference noise floor; combined with the CoTail evidence that blanket isolation loses to measured protection, core isolation stays out of scope

## Strix Halo negative results and kernel landscape (2026-12-24)

440. Damen Knight Strix Halo negative results (B measured): decode is bandwidth-PINNED at 95% of the read ceiling; memory/fabric overclock architecturally locked — SKU-binned, rate-matched fabric, BIOS unlock fails requiring SPI programmer recovery; validates the memory-overclocking prohibition

441. AMD ROCm Strix Halo vendor documentation (A): GART/GTT mapped-not-partitioned semantics confirmed; memory physically shared with no discrete-VRAM distinction; strengthens the amdmem promotion base

442. Linux 6.18/7.2 memory landscape (A- kernel reporting): per-process THP opt-out, automatic mTHP, MGLRU reclaim improvements up to 30% — the kernel keeps absorbing what manual memory tuning used to provide; reinforces read-only diagnostics

## Cgroup I/O control and capture-cost evidence (2026-12-24)

443. IISWC cgroup I/O design space (A- peer-reviewed): io.max static with no prioritization — maximums do not guarantee minimums, utilization fell to 33%; io.latency enforces P90 targets by halving violator queue depth; guardrails are trade-offs

444. arxiv 2508.20274 predictable serving (B+ 16-GPU cluster, CI-measured): bounded cgroup io.max windows plus MPS quotas and PCIe-aware placement cut p99 20.0 to 16.5ms — measurement-guided guardrails echo CoTail

445. vllm-metal capture cost (B+ documented measurement): Metal frame capture runs inference 50-100x slower — thousands of dispatches per token magnify instrumentation catastrophically; quantifies the Metal debug-environment warning

## NUMA policy matrix and idle-power evidence (2026-12-24)

446. NUMA-Torch policy matrix (A-/B+ 144 cells): interleave geomean 1.08x but worse than default in 44/144 cells; localalloc 1.12x; single-socket binding catastrophic 0.59x — default placement near-optimal, manual policies as likely to hurt as help; strongest evidence yet for no-NUMA-automation

447. llama.cpp #11733 dual-socket analysis (B numatop-instrumented): prefill doubles across sockets, decode flat or worse — weight pages resident on the wrong socket (RMA/LMA 1.4 vs 0.0); placement engine/workload-specific

448. Watt Counts energy benchmark (B+ multi-GPU): server deployments idle-dominated (96% idle at low load) — TDP a poor proxy, idle power drives efficiency rankings; validates the idle-power measurement emphasis

## Filesystem and scheduler evidence (2026-12-24)

449. JKIOTS filesystem startup study (B+ peer-reviewed 5-rep): cold-cache ext4/XFS/Btrfs differences real, warm-cache gap small; latency driven by model-loading not generation — startup-only effect, below any recommendation bar

450. storage-path-bench (C+ community tooling): encodes the measurement-hygiene variables for storage paths (mount/readahead/cache state/mmap-vs-read/NFS nconnect) — methodology reference for the interleaved-measurement proposal

451. EEVDF regression measurements (B+ independent controlled): persistent -5.1 to -7.4% throughput and +7.8-10.2% P50 latency versus 6.5 CFS on database workloads through 6.15, corroborated by Meta production HHVM — kernel scheduler version is a single-digit performance variable, feeding boot-to-boot variance

## I/O scheduler evidence (2026-12-24)

452. ACM NVMe scheduler characterization (A- peer-reviewed): all I/O schedulers hurt throughput versus none on modern NVMe — BFQ 0.43-0.63x, kyber/mq-deadline 14-47% cost; microbenchmark-grade, inference impact unmeasured — watch item below the integration bar

453. ACM kyber configuration space (A- peer-reviewed): write interference drops concurrent read throughput 76.5% and inflates P99 24.2x — write-heavy housekeeping during serving measurably degrades read latency; supports housekeeping-during-idle operational guidance

## Thermal measurement evidence (2026-12-24)

454. Tri-serve intra-prefill throttling (B+ Nsight-instrumented): clocks fall ~1300 to ~1000 MHz WITHIN a single prefill losing ~20% — thermal confounding exists inside one inference phase, not just across targets; idle periods keep SM clocks pinned at 2500MHz/60W+, corroborating the parking tax

455. DGX-2 thermal evaluation (B+ 16-GPU): position-dependent throttling and up to 23% power variation across identical GPUs — cross-system variance exists within one chassis

456. thermal-aware scheduling literature (B+ production-trace): inlet temperature 28-41C measurably changes inference throughput — ambient temperature is an uncontrolled variable in most community comparisons

## Memory-clock leverage and platform-maturity evidence (2026-12-24)

457. DDR5 speed vs inference measured (B- controlled): 4800 to 6000 MT/s gave +20-23% generation on CPU inference — memory clock is a first-order CPU-decode lever living in firmware/SKU territory outside OS scope; documents the leverage honestly while validating the overclocking prohibition boundary

458. loFT EPYC thread scaling (C+ operational): bandwidth saturation onset at 14 of 16 threads, sweet spot 13 — beyond-bandwidth threads are pure contention; engine-owned, no universal number

459. distro/platform comparisons (B- standardised harness): measurable llama.cpp differences across distros on identical hardware; Windows beating Linux on Snapdragon X2 due to disabled cpufreq boost — platform/kernel maturity is a real performance variable

## Allocator and hugepage-environment evidence (2026-12-24)

460. Tensward glibc hugetlb measurement (B measured): GLIBC_TUNABLES=glibc.malloc.hugetlb=1 cut page faults per request ~124k to ~1.85k, throughput up to +21%, TTFT a fifth sooner — engine-environment-owned, zero-cost, integrated as a linux guidance advisory

461. allocator evidence (B-/B): mimalloc +133% on 96-core Arm PyTorch, jemalloc +1.4-2.4% at high concurrency — the allocator can cost more than the math; engine-owned

462. GB10 December landscape (B forum multi-report): R580/Secure Boot update-path questions, CVE-2026-65152 applicability unresolved, SEC2 GPU init failures ending in RMA, USB-PD firmware discrepancies — firmware updates carry real stability risk, consistent with the hands-off stance

## Streaming-latency and cgroup anti-pattern evidence (2026-12-24)

463. Nagle/token-streaming measurements (B+ A/B plus academic corroboration): TCP_NODELAY cut mean TTFT 66% and P99 ITL 79% in token-streamed serving; independently 17x lower token-gap tail — socket-option-owned, no OS automation exists; explains a class of slow-streaming reports

464. ollama hardening-guide anti-pattern (C+ operational guides): popular production guides recommend MemoryMax on inference services — but measured GB10 evidence proves cgroup limits cannot contain CUDA memory; the guides yield false confidence and validate the MemoryMin design

## Virtualisation evidence correction (2026-12-24)

465. Computers journal passthrough study (A-/B+ paired TOST): all six virtualisation platforms within ±5% of bare metal (max spread 2.0%) — contradicts the earlier 21% KVM figure; configuration quality the likely explanation; doctor note updated to present both honestly

466. dkiiv LXC boundary measurement (B careful methodology): -0.12% tok/s — the container boundary is below measurement noise when measured properly

467. TEE/memory-encryption overhead (B+ multi-study): H100 TEE under 9% average; memory bandwidth drops ~50% with SEV/SME — memory-bound decode cannot escape the encryption bandwidth tax

## Storage-encryption and compression evidence (2026-12-24)

468. LUKS/dm-crypt variance (B+ multi-datapoint): cost ranges from 4.8% to a 90% collapse depending on configuration — dm-crypt thread-offloading is the mechanism; encrypted-storage inference boxes must measure their own model-load path rather than trusting either folklore direction

469. zswap compressor measurements (B+ kernel-dev plus structured benchmark): zstd ratio 7.25x vs lz4 1.99x but execution-time differences marginal; zswap helps only when the working set compresses — quantised model weights are high-entropy and compress poorly, so compression cannot manufacture model capacity

## Model-loading and cpu-isolation evidence (2026-12-24)

470. mmap vs direct-io loading (A- multi-system): direct-io cold loads 16-76% faster than default on five NVMe systems; warm loads favour mmap up to 29x — dio is an NVMe cold-start optimisation, runtime-owned, advisory evidence only

471. OS-noise isolation measurements (B+ peer-reviewed): tuned isolcpus/nohz_full cut OS noise 0.5484% to 0.00001% — designed for latency-critical networking, inference magnitude unmeasured, boot-parameter-owned

## RDNA idle-power and numa-binding evidence (2026-12-24)

474. RDNA3 resident-model idle power (B measured): HIP/ROCm burns 80-87W idle with a resident model, Vulkan settles to the 5W floor — backend choice dominates warm-model idle power; integrated as an amd guidance advisory

475. NUMA binding for offload serving (B+ upstream benchmarks): correct binding gave ~1.5x on offload-heavy GB200; vLLM merged automatic Arm NUMA binding doubling throughput — engine-owned, advisory evidence

## Memory-bandwidth and mitigation-folklore evidence (2026-12-24)

472. RAM-speed decode scaling (B+ controlled plus operational corroboration): 4800 to 6000 MT/s gave +20-23% generation; one operator measured 2.3x after discovering RAM at 2000 MT/s for months — integrated as linux doctor dmidecode detection of below-rated memory speed

473. mitigations=off folklore debunked for inference (A- peer-reviewed): modern CPUs pay ~3% on OS-intensive workloads and compute-intensive single-process workloads — the decode profile — show no significant slowdowns; the folklore is a syscall-heavy-workload relic and the security cost is real

## ReBAR and ECC evidence (2026-12-24)

476. ReBAR-off Vulkan decode penalty (A- upstream multi-card): decode 13.9 to 37.1 tok/s on RX 7900 XTX without Resizable BAR, +110% on RX 6600M — buffers overflow the 256MiB BAR window into system memory; integrated as amd guidance detection of the visible-VRAM ratio

477. ECC bandwidth costs (A- peer-reviewed): DDR5 ECC parity costs 25% of bandwidth capacity, GPU in-band ECC adds 41.9% memory accesses — hardware-fixed context for why memory-bound decode underperforms bandwidth specifications on ECC hardware

## Serving CPU-overhead evidence (2026-12-24)

478. vLLM CPU-overhead decomposition (B+ vendor profiling plus peer-reviewed): pre-v1 serving spent 33% on HTTP, 29% on scheduling, 38% on actual GPU execution — CPU-side dominates small/fast-model serving; validates the protect target focus

479. small-model saturation failure (B- controlled sweep): a 1B model cannot saturate an A40 at any concurrency while 7-8B models saturate rapidly — OS CPU tuning yields most on small-model multi-tenant serving

## Thread-scaling and firmware-cost evidence (2026-12-24)

480. hybrid-CPU thread scaling (A- randomized-order artifact): contradictory measurements resolve through methodology — ascending sweeps confound thread count with thermal drift (15-61% from order alone); past-peak failure is predictability collapse not speed, headroom is the mechanism; strong corroboration of the interleaved-measurement proposal

481. DGX Spark firmware field report (B+ 8-unit controlled): post-update fp16 burn 11% lower at equal clocks and same power — firmware updates can silently cost double-digit compute; measure before/after any firmware update

## KV-cache and frequency-cap evidence (2026-12-24)

482. KV-cache memory waste (A peer-reviewed): pre-paged systems wasted 60-80% of KV memory; PagedAttention kernels cost 20-26%; vLLM wastes 38.2% on sliding-window models vs Jenga 0.04% — engine-internal memory management dominates GPU memory efficiency, OS cannot touch it

483. frequency-cap CPU-inference energy (B+ cross-platform): caps preserved 91-99.5% of token generation while cutting package power 27% and invocation energy 22% on Zen 5 — memory-bound decode is frequency-insensitive; strengthens the linuxpower evidence base

484. RAPL capping control quality (B+ controlled): within 90% of optimal at high caps, under 65% at aggressive caps — power capping is efficient only in the generous regime

485. KV-cache layout on production traces (B+ trace replay): RadixAttention hit rate 38.7% and +81% throughput over PagedAttention — serving throughput is largely software-policy

## Swap-tail and kernel-version evidence (2026-12-24)

486. swap-induced tail latency (B+ controlled vLLM): swap-in stops CPU-side serving threads — throughput barely changes but p95/p99 tails worsen substantially; mean-throughput benchmarks miss memory-pressure damage

487. EEVDF transition hazards (B measured reconstruction): the CFS-to-EEVDF transition removed scheduler tuning files — boot-time tuning silently failed across kernel upgrades; validates detection-over-configuration

488. Linux 6.18 LTS on Zen 5 (B multi-benchmark): worthwhile gains over 6.12 LTS across HPC workloads; kernel version is a real performance variable

489. driver-version variance (B+ controlled plus upstream counterpoint): within 5% across 550/580/595 — but nvidia-580 caused a 23x GGUF regression upstream; usually noise, occasionally catastrophic, so measure after any driver update

490. small-form-factor throttling (B+ microbenchmarked): power-limit throttling is continuous and workload-dependent, thermal throttling a sharp step at the ceiling — sustained inference often stays clear where training loads would not

## RDNA bandwidth-utilization and cold-start evidence (2026-12-24)

491. RDNA4 bandwidth utilization (A- roofline analysis): dense models reach 79-83% of memory bandwidth on Vulkan, MoE only 56-61% — MoE decode is latency/occupancy-bound, not bandwidth-bound, so bandwidth levers yield less for MoE serving

492. LMCache bimodal page-cache cost (B+ trace-measured): KV-cache offloading is free only while resident in page cache — the cost model is bimodal zero-or-storage-bound; more cache-state-honesty corroboration

493. ollama cold-start measurements (B repeated pairs): 9.6GB model cold loads 9.7s versus 0.37s warm (26x); default five-minute eviction means idle interactions always pay cold costs — engine lifecycle policy, advisory

## Cross-platform MoE and hardening-cost evidence (2026-12-24)

494. cross-platform MoE kernel-boundedness (B+ convergent): mainstream stacks run MoE decode at 38-45% of memory bandwidth on Apple Silicon — matches the RDNA4 finding; MoE decode is kernel-quality-bound everywhere, engine kernels are the lever not OS tuning

495. systemd hardening costs (B measured): each hardening feature adds a seccomp BPF program — 0.6-3.76% TPS depending on rule count, per-syscall so syscall-heavy workloads pay most; compute-bound decode barely notices

## Power-frontier and interrupt evidence (2026-12-24)

496. ELF energy-latency frontier (A- dense sweeps): every GPU-model pair has a measured energy-optimal operating point — the optimal cap is workload-specific not universal, supporting measure-first power-cap design over fixed presets

497. PALS MoE power response (B+ measured sweeps): compute-bound models benefit from power caps, memory-bound decode does not — convergent with the inert-cap finding; power-cap response is architecture-dependent

498. calibrated interrupts (A- peer-reviewed): coalescing heuristics fail without latency semantics — calibrated interrupts gave up to +35% throughput and -37% latency but need device-interface changes; blanket coalescing tuning is workload-dependent

## Quantization memory-locality evidence (2026-12-24)

499. quantization memory-locality profiling (A- hardware counters): FP16 shows the worst cache miss rate (40% vs 17-23%) and highest TLB miss rate (13%) — quantization wins twice for decode, once on raw bytes and once on memory-system efficiency; explains superlinear lower-bit speedups beyond naive bandwidth math

## Memory-channel-count evidence (2026-12-24)

500. memory-channel decode scaling (A- one-variable controlled): dual-channel versus single-channel gave +52-58% token generation, corroborated at ~3x on Core Ultra — the largest hardware-configuration lever for CPU decode after XMP; detection unreliable cross-vendor, advisory evidence

501. writeback tunable mechanics (B measured): dirty_ratio is a share of dirtyable memory not installed RAM — a common misreading corrected; write-path only, irrelevant to decode but affects model downloads on slow storage

## RT-kernel and SMT evidence (2026-12-24)

502. PREEMPT_RT measurements (B+ multi-board): worst-case scheduling latency improves ~294x at roughly 1% throughput cost — inference serving has no hard deadlines, so RT kernels are the wrong hammer; validates never touching kernel replacement

503. SMT efficiency for ML workloads (B+ multi-study): SMT efficiency 80-100%; disabling costs 13% geomean on Zen 5 EPYC and up to 33% on some Xeon workloads — the disable-hyperthreading folklore is backwards for throughput-bound inference
