# Evidence hunt ledger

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
