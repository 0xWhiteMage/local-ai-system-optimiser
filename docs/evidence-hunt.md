# Evidence hunt ledger

> **Structure note (December 2026):** wave entries from number 506 onward live as
> individual files in [evidence-waves/](evidence-waves/) — one file per wave — so
> concurrent contributions never conflict. This file holds the full digest: curated
> entries through 503, then the topic digest and the second-campaign digest covering entries through 2679.
> The wave files remain the canonical per-entry records.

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
- **Best-efficiency GPU clocks sit at the end of the V/F curve's floor**: pre-registered curve-edit experiments across four consumer cards and three architectures (1088 sweeps) — running each workload at its best clock instead of the highest gives mean efficiency gains of 55.9% (RTX 5060 Ti) and 38.9% (3070 Ti), the strongest evidence yet for clock ceilings; per-workload variation is exactly why the project measures rather than presets (547).
- **Power excursions make same-GPU variance structural**: LLM kernels fluctuate two orders of magnitude in arithmetic intensity at sub-millisecond timescales — faster than power management responds — so run-to-run variance on identical hardware is partly power-management-induced, not random (513). NVML readings after cap changes are contaminated by settling; the first measurement window must be discarded (548).
- **Memory clock is a first-order DVFS dimension independent of core clocks**: stepping memory clock down raises latency +163-224% for EVERY workload including DRAM-free L2-resident compute — validating the prohibition on persistent memory-clock locking with measured cross-workload costs (565).
- **Throttled machines can stay throttled until reboot**: 150-minute controlled chamber traces show frequency recovering only after restart in some thermal paths — a machine that was hot an hour ago may still be slow, confounding any before/after comparison (535, 536).
- **GB10 inference power corroborated independently**: LLM inference measured at 60-90W system-wide while idle is 31.5-45W and stress reaches only ~200W of the 240W adapter — memory-bound decode sits far below power/thermal caps on this hardware too (541, 542).

### Memory, storage, and mmap

- **Large storage readahead catastrophically degrades mmap-streamed decode** when the model exceeds RAM — 11.8 tok/s at 128 KiB falling to 0.10 at 8192 KiB, replicated; upstream engines now prefetch properly, so the project's default was corrected back to 256 KiB (9, 10, 11, 325).
- **THP evidence genuinely conflicts**: +21% in one llama.cpp workload vs upstream opt-in caution and tail-latency inflation in formal analysis — `madvise` is the defensible middle and the target stays experimental (1-8, 218).
- **KSM must never run on inference hosts**: 5-10.9x co-running tail-latency inflation measured (124); zram/zswap stay read-only because sizing failure modes are real and cross-system (222-224).
- **The GB10 vendor NVMe interrupt-coalescing service measurably harms random reads** (3.7x slower at queue depth 1) — mmap model loading is random-read heavy — but evidence is single-operator, so the project reports rather than mutates (285).
- **A reboot alone measurably improves throughput (~+3.4%)**: before/after comparisons spanning a reboot are confounded by the reboot itself (290).
- **The mmap memory cliff is quantified**: losing just 6-9% of the memory a model needs removes 70-90% of decode speed — LRU eviction fights the sequential decode order, so "just barely doesn't fit" is the worst case, a cliff not a slope (395, 366).
- **Partial GPU offload is a last-resort capacity extender**: measured academic profiling — even three offloaded layers cost a third of decode throughput, near-total offload 84-88% for up to 2.54x context (382).
- **No single optimal memory-loading default exists**: controlled academic evidence — mmap degrades stepwise under memory constraint while read() fails entirely in partial offload; the trade space is genuinely workload-dependent, validating read-only memory tuning (366).
- **Compressed swap barely works on KV-cache data**: lz4/zstd achieve only 0.2-9.3% savings on KV tensors — high-entropy data doesn't compress, a measured refutation of the zram-for-inference community suggestion (532).
- **THP compaction stalls are a production trap on fragmented hosts**: TensorRT-LLM's incident — madvise-hugepage pools entering synchronous compaction collapse from GB/s to GB/min and the host-wide NVIDIA driver lock stalls ALL CUDA startups; at 300GB/rank the server could not start (527). Redis's fork/CoW evidence (0.25ms per 2MiB fault) shows the cost is workload-specific in the other direction too (517).
- **CFS bandwidth throttling degrades tail latency up to 5x even at unchanged utilization** — throttling adds up to a full period of dead time per boundary; latency-sensitive inference in containers does better with weights/shares than hard quotas (509, now detected read-only in doctor).
- **Swap on a serving machine is a measured tail-latency amplifier**, not just a throughput issue — controlled vLLM experiments show swap activity correlating with p95/p99 amplification (531); cgroup memory limits are not reservations and soft limits behave unlike operators expect in production (539, 540).
- **Context depth is a first-order benchmark variable**: decode at depth 8192 is only 15% of depth-0 — worse than pure bandwidth predicts because attention compute itself becomes bottleneck; speed claims must state depth (553, 554).

### Platform-specific

- **GB10**: the definitive 5-repetition dataset validates the project's exact 2200 MHz GPU cap and 3000 MHz CPU cap designs — decode cost inside noise, prefill small, power and temperature gains large (215). `-pl` power capping is documented N/A on GB10; clock ceilings are the correct mechanism (wiki deep-reads). ConnectX hotplug power saving is automatic when uncabled.
- **AMD Strix Halo**: AMD's own documentation prescribes the TTM `pages_limit` raise `amdmem` implements (promoted to recommended opt-in); `amd_iommu=off` has a real prefill gain but AMD's own debug tooling found it eliminates hardware sleep entirely and breaks the NPU — kernel 7.4 PerfOpt is the legitimate path (300, 305-308). RDNA4 `power_dpm` `high` pins clocks *low* — the direction inverts by generation (PR #63 evidence).
- **Apple Silicon**: the GPU wired-memory ceiling is the one capacity unlock with vendor documentation; power mode is the largest throughput lever; the firmware thermal limiter (344) means sustained throughput depends on cooling more than any OS tunable (20, 21, 197, 198). The ceiling has a documented failure mode — when the wired working set approaches physical capacity, decode collapses ~5x because command buffers page on every token; the fix is headroom, not a higher ceiling (386, with positive counterpart measurements 387, 388). Compressor footprints above a few GiB on inference machines can mean cold model-weight pages paying decompression per access (368, 369). FileVault plus enabled sleep is a dangerous combination for headless Macs — corroborated wake-sequence failures leave fans at 0 RPM in the SMC "Silent Running" state (356-362).
- **Intel Arc/Xe**: the 210W-class efficiency knee is reproducible on Arc B70-class hardware — 98.6% of decode at -11.6% energy/token — but evidence remains too thin for promotion (72). Before tuning anything: controlled same-machine evidence shows Vulkan decode doubling between Mesa 26.0 and 26.1, and independent measurements put the SYCL backend 1.9-3.5x ahead of Vulkan for generation — driver version and backend choice dominate OS tuning (371, 372).

### What the hunt rejected

Engine-owned levers (flash attention, speculative decoding, SYCL/XMX kernels, NCCL tuning, io_uring loaders) dominate the performance landscape but are out of project scope — the project tunes OS/hardware, never engines. NUMA pinning automation would chase the wrong bottleneck: academic evidence shows synchronisation rather than weight placement binds multi-socket inference, and microbenchmark penalties do not transfer proportionally to end-to-end inference (373, 374, 380). Docker is measurably free for inference (0.03%) while KVM costs a fifth of performance — containers are deployment convenience, not a tax (378). Small GB10 clusters need no fabric tuning — zero congestion events in 110 measurement cells on a factory-default switch; latency, not bandwidth, binds multi-node decode (370). Prohibited items keep resurfacing in community guides (IOMMU weakening, deprecated `gttsize`, memory-clock locking, fan control), which validates their exclusion. The lone promotion evaluated and rejected with documented cause was `linuxpower`, on a power-source confound in its evidence base.

---

## The second-campaign digest (entries 1069-2679)

The 1000-PR wave campaign closed with the ledger at 2679 graded sources; the closing
synthesis (2679) records the dominant finding replicated at every layer: no universal
configuration exists, and every optimum is an operating-point function of hardware,
workload, version, and system state. The entries below are the campaign's strongest
additions to the topic digest above. Full per-entry records live in
[evidence-waves/](evidence-waves/).

### Promotion and tier verdicts from the campaign synthesis

- **amdmem** sits in the strongest possible evidence position: AMD's official ROCm Strix Halo optimisation guide matches the target verbatim (2624), AMD publishes its own apu-memory-tuner guide recommending exactly what it implements (2537), and independent operators converged on the same parameters (1899-1900, 1907). It stays recommended opt-in rather than default-on because it requires reboot and raises memory-pressure risk — the vendor documentation validates the current tier rather than pushing higher.
- **cpugov** evidence strengthened substantially: schedutil measured 60% lower throughput than ondemand at *identical power* in peer-reviewed network workloads (2572), EPP power-saving measurably violates tail-latency QoS on Triton inference servers, microsecond-scale sleeps reset CPU frequency for 8ms of busy time, and upstream is patching per-core EPP boost *because no existing configuration serves bursty workloads* (2412-2414). Correctly experimental: research governors win both axes, so no shipping governor is the answer.
- **thp** evidence darkened and brightened simultaneously: kernel documentation itself admits hugepage allocation grows expensive as systems age and recommends madvise over always for memory-constrained systems (1869), NUMA-locality-beats-hugeness was confirmed by kernel devs on every platform tested, and production JVM pauses hit 55 seconds from split-collapse churn — while upstream llama.cpp now ships opt-in hugepages with 27-37% runtime reduction and modern glibc hugepages large mallocs by default (2553-2554). MongoDB *reversed* its own THP guidance at v8.0 because its new allocator behaves oppositely (1914, 2345): even within one application, the answer is allocator-version-dependent. Correctly experimental.
- **Nothing promoted to default-on** across the entire campaign: every strong finding was engine-owned, hardware/workload-dependent, or confirmed an existing tier.

### Decode physics and the bandwidth myth

- **Batch-1 decode is latency-shaped, not bandwidth-shaped**: +26% measured HBM bandwidth on V100 gave zero decode gain (2033); a 44-GPU study found decode memory-bound in type but latency-floor dominated in practice (2035); CPU inference throughput collapses before DRAM ever saturates (2024). This is why OS-level bandwidth tuning mostly cannot move single-user decode.
- **The mmap memory cliff quantified**: losing just 6-9% of required memory removes 70-90% of decode speed because the LRU evicts exactly the page needed next in sequential scans (2659). Memory is not fungible below the working set.
- **Tensor cores sit 88% idle during decode across all attention architectures** — power-cap inertness is structural, replicated (1524).
- **GQA factor pins long-context arithmetic intensity**: batch cancels exactly, so concurrency stops helping at long context; decode is memory-bandwidth-bound even at batch 32 (2335-2337).

### GB10 and cluster evidence

- **The 2200 MHz clock knee replicated four independent times** on target hardware: decode cost inside noise, power −36%, throttling eliminated; but prefill pays +3.9-13% because it is compute-bound, so the trade is a workload-mix function (1759, 1943). Correctly user-selectable.
- **Hidden performance states**: the GPU silently alternates between fast and slow states differing 3x in memory bandwidth with nvidia-smi reporting identical clocks — states flip every 7-32 seconds and only power draw betrays them (2143). Irreproducible GB10 benchmark variance across operators is partly this.
- **Eight identical units split into two memory-bandwidth tiers** with bit-identical software: cross-unit hardware lottery is real, single-unit measurements generalise poorly (1942).
- **Thermals are cooling-limited, never power-limited**: peak draw 49-65W against a ~140W budget; one backwards case fan cost 18°C and sustained clocks; a firmware update *reduced* fan aggressiveness as a reproducible regression; fan control is firmware-owned (2300-2303).
- **TP decode degrades 13x crossing node boundaries while TTFT keeps improving** — prefill and decode scale oppositely (1332). TP communication is 30-40% of decode latency even on NVLink (2610).
- **NCCL picks the wrong protocol at exactly decode message sizes** on GB10 clusters — a software artifact masquerading as a hardware ceiling (1932).
- **DirectIO loads GPT-OSS-120B on a Spark in 10.5s vs 110s mmap** (1710); MAP_POPULATE reads 2.4x the bytes on oversized models (1709).

### Memory management internals

- **zone_reclaim_mode collapse**: 5.56 → 0.08 GB/s, 70x — Meta formally deprecating the knob (1575).
- **Proactive compaction**: hugepage allocation p95 latency 33.8ms → 429µs, two orders of magnitude (1561).
- **Compaction tail catastrophe**: median 22x, p99.999 10000x allocation latency inflation measured (1470 area); fragmentation measured across Meta's fleet: 23% of servers cannot allocate even one 2MB contiguous block, and it happens in the first hour, not gradually (1653).
- **Direct reclaim at just 2% of reclaims dominates allocation latency** — the allocating thread flushes up to 1024 dirty pages itself; validates watermark headroom (2578). Facebook measured the direct-reclaim thundering herd that motivated `watermark_scale_factor` — vendor-grade evidence for the watermark design (1929).
- **KSM degrades co-running workloads 3.3x** with the cache-pollution mechanism identified (1467) — corroborates the doctor detection.
- **Zero-copy KV offload measured 20x slower than buffered swap** on PCIe — implementation decides everything (1531).
- **PyTorch `expandable_segments` halves the fragmentation gap** in Meta production A/B: −7.25GB reserved at zero throughput cost (2564). The default allocator wastes up to half; 58-89% effective utilisation measured (1690).
- **glibc arena count collapses to 8 when threads are pinned early** — 10x deserialisation slowdown (2115).
- **PSI exposes thrashing directly**: /proc/pressure/memory `full` stalls mean all tasks stalled simultaneously; Facebook's oomd uses it in production (2590-2591) — now doctor-visible detection.
- **Compaction counters vendor-documented** via /proc/vmstat compact_stall/success/fail with aging-cost acknowledgement in kernel docs (2585-2586) — now doctor-visible detection.

### Apple Silicon

- **The memory limits are structurally unsafe by default**: a stock MLX server kernel-panicked an entire Mac Studio at 83.5% wired memory while `memoryPressure` reported false — the OS safety signal does not cover GPU memory — and MLX's default limit exceeds Metal's own recommendation on every Mac (1884-1885). Two further IOGPU.kext panic classes documented (1992-1993); `mlx_lm.server` wires ~75% of RAM at startup invisible to every OS reclamation path. Hard validation of the macgpu headroom design.
- **Removing application-level caching sped MoE streaming 38%** because the Metal LRU forced memory-compressor thrashing (1472).
- **Metal driver wiring mechanism quantified** — validates the macgpu design from inside the driver (1718).

### AMD

- **AMD vendor-documented GTT semantics**: mapped not partitioned, dynamic, reclaimable — the exact semantics amdmem implements (2403).
- **The GFXCLK-stuck family extends to discrete RDNA4** where `high` is insufficient — only `profile_peak` holds clocks, at the cost of utilisation telemetry (2159). Concurrent GPU+NPU load with dynamic fabric clocking causes machine-check errors and host hangs (2160) — the AMD power defaults are stability-critical wrong for inference, but the correct fix varies by card: correctly experimental.
- **Backend choice is workload-dependent even on one machine**: Vulkan wins decode +13.3% while ROCm wins prefill +27.7% on identical Strix Halo builds (2243).
- **Strix Halo bandwidth measures 76-82% of spec** (1290 area); the vendor optimisation guide matches amdmem verbatim (2624).

### Serving and scheduling (engine-owned, advisory)

- **Prefix caching is a 6.5x TTFT reduction** at 8K-token shared prefixes — the single largest latency variable for agentic workloads (2581). The cache-thrashing cliff: above the all-miss capacity threshold, hits cease entirely and median latency multiplies 20-35x (2119).
- **Chunked prefill multiplies serving load 4-6x** under strict SLO — the scheduler is the largest controllable serving variable (2546).
- **Speculative decoding is a batch-1 technique**: speedup decays 1.73x→1.21x as batch grows and degrades latency at high request rates (2123-2124), while MTP gives +81% on bandwidth-bound single-stream (2112) — both true, concurrency is the variable.
- **Ollama does not batch**: aggregate throughput at 32-concurrent is 39-74 tok/s vs vLLM 300-936 on identical hardware, replicated across three GPUs (2110, 2328). Engine selection is a 4-5x decision.
- **Prefill-decode disaggregation loses to colocated equal-resource baselines** at every batch size — the celebrated OSDI result does not survive equal-GPU comparison (2040 area).
- **Output lengths are memoryless at population level but rank-learnable** — reconciled: scheduling gains come from distributional ordering, and intrinsic variance floors (P99/P50 ratios averaging 10.77) cap prediction (2235-2236).
- **Python GC is the largest CPU cost in saturated serving workers** (36-50% wall time) — vLLM/Dynamo adopting freeze+thresholds for +35% ceiling (1945).
- **KV cache quantisation is surprisingly harmful for latency** — decompression math costs more than the bytes saved buy; the benefit is purely capacity-mediated (2227), and errors accumulate across layers and timesteps so static benchmarks underestimate degradation (2341). FP8 KV collapse vendor-documented: 91%→13% accuracy at long context (1990s).

### Virtualisation and platforms

- **VM passthrough tax quantified**: Proxmox VM −26.5%, KVM −17%, OpenStack −23% decode vs bare metal; LXC containers only −4.6% (2528). Deployment platform is a first-order performance decision.
- **The Windows penalty decomposed**: half the deficit in the Windows runtime path, half in WDDM — Linux userland on the same driver recovers half (2102).
- **perf both perturbs and mismeasures**: inflates runtime 40% while underreporting cycles 76%; PAPI/PMU accurate (2534).
- **CUDA unified memory spans a 300x bandwidth range** under one interface depending on placement state — validated on the DGX Spark itself (1737).
- **Linux kernel 5.10→7.4 longitudinal**: +24% throughput at 83% of the power (1915). The kernel scheduler misplaced wakeups systematically for a decade (2550s).

### Measurement methodology

- **Uncontrolled benchmarking carries 15.2% run-to-run variance vs 2.2% controlled** (2677); interleaved repeated measurement is mandatory.
- **GPU-Util flat during a 30% fleet regression** — utilisation telemetry cannot detect memory-bound slowdowns (1470 area).
- **Power capping is illusory in decode**: H200 draws under half its rating at batch-1 — the cap never binds while dashboards say it works (1780 area); but caps *do* bind at serving concurrency, 780→2191 tok/s across 200-700W on H100 (1996). Both true: the variable is utilisation.

---

## linux-memory-io domain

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

## NUMA and memory-placement evidence — waves 504-1068 (2026-12-24)

513. PACER power-excursion variability (A- first-of-kind characterization): LLM kernels fluctuate two orders of magnitude at sub-millisecond timescales, faster than power management responds — excursions trigger throttling producing intra-GPU run-to-run variance on identical workloads; same-GPU benchmark variance is partly power-management-induced, corroborating the interleaved-measurement need
537. dual-socket EPYC NUMA measurements (B+ controlled, likwid-verified): 78-80% of theoretical bandwidth per socket; dual-socket token generation falls far short of 200% theoretical scaling — the synchronisation-over-placement finding corroborated with bandwidth evidence
538. dual-socket slowdown with default threading (B reproduced): naive dual-socket runs SLOWER than single (253 vs 146 ms/token) despite double cores and bandwidth — threads split across sockets contend for remote memory; measured demonstration of why NUMA pinning is advisory rather than automated
601. NVMe APST latency trap (A- controlled interleaved, inference-specific): 100ms default bound silently picks deepest sleep — cold reads after idle pay 33ms p90 vs 3.6ms at 25ms bound; model-weight staging is the motivating workload; one-shot cold-access cost invisible in steady-state benchmarks
617. NUMA interleaving recovers virtualisation losses (A- IPDPS controlled): recovers most SEV loss and improves even native HPC — but prior work found single-node best for virtualised workloads; outcomes invert across workload classes
618. NUMA bandwidth channel-matching (A- controlled scaling): bandwidth peaks when threads match memory channels; 1.5x oversubscription can help slightly, beyond degrades — thread-count vs memory channels is a first-order dimension
619. NUMA placement policies measured (B+ multi-policy counters): first-touch vs interleave vs localalloc — consolidation congests interconnects and controllers; tension intrinsic, no universal policy
620. AutoNUMA balancing evaluation (B+ controlled): automatic migration can help or hurt by workload phase — itself a benchmark noise source and production latency risk for stable large-memory workloads
700. AutoNUMA harm systematic (A peer-reviewed): default config 86% slower than interleave+disabled despite HIGHER locality — locality is not performance
701. NUMA migration cost (A- vendor measured): kernel migration time vanishes when disabled; geomean speedup 2.4x interleave — migration machinery itself first-order cost
702. AutoNUMA application-dependent (B+ peer-reviewed): same app improved or hurt by invisible characteristics — no universally safe config
703. local access ratio invalid proxy (A- peer-reviewed): higher LAR configs 86% slower — NUMA tooling optimising locality chases the wrong objective
704. AutoNUMA tuning deprecated (B docs): kernel 5.10 removed scan-period parameters — guides advising them obsolete
829. NUMA penalty smaller in inference (A- 30-trial): 48% STREAM penalty shrinks in real inference — microbenchmarks do not transfer linearly
830. NUMA-aware TP 2.63x prefill (A- multi-platform): socket-local enforcement transformative — but compiler-level not OS-level
831. default allocation NUMA-unaware (B+ analysis): multi-socket CPU inference misconfigured out of the box
832. llama.cpp NUMA persistent problem (C+ community): engine-level allocation behavior dominates — OS pinning must defer to the engine
950. tail latency systemic (A- production): background, reordering, interrupts, power, NUMA interact — never single-fix
1049. NUMA process policies inconsistent (A 144-config): interleave worse than default 44/144 cases, single-socket 0.59x — naive policy helps less than half the time
1050. cross-socket penalty measured (A- controlled): 38% Ice Lake, interleave 48-55% of bandwidth — real but smaller than naive models
1051. runtimes reach half bandwidth (A- controlled): interleave 2.08x distribute 2.44x of 4x theoretical — synchronisation dominates placement at scale
1052. first-touch fails in practice (B+ analysis): NUMA-oblivious thread pools break allocation-time locality

## Interconnect and PCIe evidence — waves 504-1068 (2026-12-24)

533. PCIe transfer overhead in on-demand loading (A- peer-reviewed what-if analysis): copy-free comparison isolates pure transfer cost — data transfer inflates TTFT 1.7-3.0x in pipelined layer loading since loading dominates the critical path
534. real-world bandwidth hierarchy measurements (B+ measured characterisation): PCIe 5.0 x16 delivers 52-60 of 64 GB/s, host memory 600-700 of 922, HBM 3.6-3.8 of 4.0 TB/s — real-world is 82-95% of theoretical across the hierarchy, the corrections needed for roofline reasoning about offload paths
567. IOMMU translation overhead on NVMe (A- controlled, repeat-validated): at most 0.6% throughput cost below saturation with signs flipping across queue depths — no consistent translation cost in this path; IOMMU overhead is path-dependent, so universal claims in either direction are wrong
568. amd_iommu off-vs-passthrough on Strix Halo (B+ controlled repeated suite): off beats pt consistently — tg +2-3% but pp +5-12% scaling with batch; ROCm/HSA queue traffic pays real cost even in passthrough. Platform-specific and phase-specific; the trade-off is now measured on both sides (gain here, total sleep-loss documented earlier) — the prohibition on IOMMU weakening stays intact
569. the hundred-wave milestone (meta): one hundred waves of continuous evidence hunting shipped detection integrations (CFS throttling, memory speed, ReBAR, KSM, compaction, PCIe width) and validated prohibitions (compressed swap for KV data, partial isolation, memory-clock locking, IOMMU weakening, speculative-decoding defaults, UMA carve-out enlargement); the dominant yield was negative evidence — measured refutations of popular community advice — exactly what an evidence-first tuning tool needs
610. amd_iommu=off quantified on Strix Halo (B+ honest magnitude): 6% memory reads but only ~2% or less on actual inference tg; iommu=pt gives NO benefit — the real-workload effect is small even where measurable
649. TPP CXL tiered memory (A- production fleet, upstreamed): within 1% of all-local baseline but requires hot/cold separation — inference weights are uniformly hot so tiering cannot help weight memory; demoted weight pages cost per-token latency
652. CXL latency tolerance (B+ workshop measurements): 19% degradation with prefetching on CXL where DRAM unaffected — prefetcher interactions differ across tiers
881. IOTLB wall caps throughput (A peer-reviewed): 150 versus 185 Gbps — not CPU-caused, translation-bound; IOMMU cost structural at high rates
882. IOTLB wall self-reinforcing (A- analysis): drops destroy locality causing more misses — small MTU multiplies pressure
1026. PCIe offload utilisation 8-27% (A controlled): bursty phase-alternating — most link capacity structurally idle
1036. CXL premium inverts under load (A- analysis): prohibitive unloaded, net gain loaded — interconnect evaluation must be at realistic load

## KV-cache evidence — waves 504-1068 (2026-12-24)

508. batch-size energy trade-offs (A- peer-reviewed): decode-heavy workloads gain nothing energetically from batching; prefix-shared workloads gain up to 2.6x at batch 8 — energy-optimal batching is workload-shaped, reinforcing measure-first
516. KV-cache perplexity kernel-path effects (B+ controlled paired measurements): at 64K context the apparent quality drop of q8_0 KV cache comes from the flash-attention kernel path (1.66% with FA on vs 0.12% off), not the quantisation rounding — quality attributions are kernel-path-confounded
532. zRAM compression ratios on KV-cache data (B+ peer-reviewed): lz4/zstd achieve only 0.2-9.3% savings on KV tensors — high-entropy data barely compresses, unlike the anonymous-memory averages compressed swap assumes; measured refutation of a common community suggestion
540. cgroup memory pitfalls + memory.high production throttling (A- two independent organisations): cgroup memory limits are not reservations — anon memory evicts page cache within a cgroup; Neon's production experience: memory.high throttling is hard to avoid and counts tmpfs/page-cache, abandoned for polling. Soft memory limits behave unlike operators expect
553. context-depth decode decay measurements (B+ controlled depth ladder): decode at depth 8192 is only 15% of depth-0 — worse than the pure-bandwidth prediction (35%) because attention compute itself becomes bottleneck; speed claims must state context depth
554. sparse-attention decode depth decay (B detailed multi-GPU reproduction): even hybrid sparse/linear architectures show near-linear decode decay with depth — 54 tok/s halving every ~50k before engine fixes; depth-decay is architecture-independent in direction though not magnitude
586. mmap on-device LLM IO behaviour (A- peer-reviewed ftrace): mmap execution is a repeated large sequential scan of weights — the bottleneck is DRAM available for page cache, not the IO interface; eviction causes repeated major faults
677. KV compression workload-aware benchmark (A- controlled cross-mechanism): compression ratio poorly predicts end-to-end performance; SnapKV can surpass uncompressed throughput while KIVI4 keeps stable quality — rankings are workload-dependent
678. prefix eviction inversion (B+ multi-trace controlled): LRU wins multi-turn, LFU wins single-turn, and each actively harms the other — no universal eviction policy exists
679. joint compression-eviction (B+ controlled): 2.0-3.6x higher request rate at equal TTFT — compression and eviction interact; optimising either alone leaves throughput behind
680. cache budget first-order (B+ controlled sweep): prefix hit ratios vary strongly with KV cache budget fraction — squeezing cache memory costs prefill recompute
743. occupancy-saturation conflict (B+ controlled): compute utilization and KV-cache capacity trade off fundamentally — optimisation is a constrained surface
769. kernel LRU fails model loading (A peer-reviewed FAST): 38% loading latency increase at 45% cache availability — kernel cannot detect accelerator transfers; eviction overhead on critical path
781. decode attention is KV-cache loading (A ICLR definitive): bandwidth-saturating partitioning yields 28x over naive — decode IO-bound even inside the GPU
783. IO-aware exact attention principle (A NeurIPS foundational): IO minimisation alone multi-x without approximation
784. decode kernel shape differs (A- analysis): query-length-1 attention needs bandwidth-saturating parallelism — training-optimal kernels wrong-shaped for decode
797. KV compression production gap (A MLSys): attention kernels not optimised for compressed KV; compression lengthens responses — published gains don't survive production
808. Mooncake production disaggregation (A production at scale): KVCache-centric architecture hyperscale-proven — storage hierarchy a first-class serving resource
841. attention-sink quantization sensitivity (A ablations): models disproportionately sensitive to first-token error — fp16 first token yields benefits especially at low bits
842. pivot tokens critical (A peer-reviewed): initial tokens attract most attention — lossless pivot KV improves every quantization method
843. initial-token eviction catastrophic (A controlled): perplexity explodes exactly when initial tokens leave cache — positions asymmetric
844. sinks mathematically necessary (A- analysis): softmax forces aggregation — sinks exist in any softmax-attention model
872. mmap pages evictable (B+ implementation analysis): page cache IS the weight store — memory pressure can evict active weights mid-inference
878. PagedAttention 1.7-8x over ORCA (A multi-model): KV fragmentation the next bottleneck — memory management lever as large as scheduling
900. prefix caching 5-6.5x TTFT (A cross-runtime): reuse converts prefill into lookup — the largest TTFT lever for RAG/agent workloads
929. reclaim success-reporting false (A phase-resolved): kernel evicts hot pages while reporting success — 3.5x slowdowns with success status
932. refault detection eviction quality (A- peer-reviewed): kernel admitting wrong evictions — available on every Linux system
945. PagedAttention kernel tax 37-42% (A- kernel measurements): block-table indirection not free — memory efficiency has a compute price
974. prefix caching confounds prefill benchmarks (A- methodological): repeated prompts become cache hits — order-of-magnitude understatement trap
979. flash attention regression ROCm (C+ community): feature parity in name not performance — kernel quality beneath API compatibility
1017. eviction policy spread (A multi-model): H2O 62 versus random 42 R-1 — policy choice first-order, and naive eviction worse than chance
1018. window eviction loses to random (A- evaluation): structured-but-wrong worse than no structure — recency discards important distance
1019. attention-based eviction dominates (A- evaluation): importance measurable from model behavior itself
1020. SnapKV observation window (A NeurIPS): head attention predictable — 3.6x speed, 8.2x memory at comparable accuracy
1021. importance head-specific (A- analysis): uniform eviction discards head-specific information — compression must be head-aware
1054. LRU eviction suboptimal (A production): frequency closes 14-27% of gap, 1.9x hit rate — default eviction measurably wrong
1055. frequency eviction live gains (A- live): 25-31% hit rate, 10.5% throughput — but loses on recency-heavy workloads
1056. eviction workload-dependent (B+ analysis): no universal winner — the right policy is a per-deployment measurement question

## Power and energy evidence — waves 504-1068 (2026-12-24)

507. TCP host tuning evidence (B+ measured): for high-bandwidth WAN flows only a few sysctls matter; the SMT-off recommendation is single-flow-latency context not throughput — nuance versus the SMT-efficiency entry; local inference serving moves tiny per-token streams where buffer tuning is irrelevant outside multi-node fabric
514. lm-Meter governor-constrained measurements (B+ peer-reviewed mobile): powersave-vs-performance governor effects on decode throughput quantified; heavy profiling overhead interacts badly with governor headroom (93% decode loss under powersave) — corroborates governor evidence
520. vLLM CuMem sleep internals (B+ source-level): sleep mode only controls tagged weight/KV pools — CUDA context state, NCCL buffers, compiled kernels remain resident; corroborates the irreducible context/communicator floor behind the idle-power parking tax
526. persistence-mode restore measurements (B+ controlled): model-restore turns 6.84s with persistence on vs 21.63s off — each idle-GPU query re-pays ~2s reinit; quantifies the vendor-documented cost in a real serving path
541. DGX Spark measured power behaviour (A- independent review): idle 40-45W, CPU-only 120-130W, full stress under 200W of the 240W adapter; LLM inference specifically 60-90W and quiet — independent corroboration that memory-bound decode sits far below power caps on GB10 too
542. Dell Pro Max GB10 power measurements (A- reproducible): idle 31.5W wall but 38W with a 200Gbps link connected — the ConnectX link itself costs ~6.5W; idle-power comparisons across GB10 systems are configuration-confounded, corroborating the ConnectX hotplug rationale
546. GGUF-metadata throughput prediction model (B+ formal model, three systems): decode throughput as bytes-per-token over measured bandwidth with per-host-per-format efficiency factors — decode is bandwidth-shaped but efficiency factors don't transfer across quantisation formats on one host
547. Headroom voltage-frequency efficiency dataset (A registered predictions, 1088 sweeps): best-efficiency clocks sit at the end of the V/F floor — verified with pre-registered curve edits on four cards across three architectures; best-clock vs highest-clock gives mean efficiency gains of 55.9% (RTX 5060 Ti) and 38.9% (3070 Ti). Strongest evidence yet for clock ceilings, with per-workload variation explaining why the project measures rather than presets
548. ELF energy-latency frontier dataset (A- dense open dataset, 6488 windows): power-cap and DVFS sweeps across 20 inference models on four datacenter GPUs; methodological contribution — NVML power readings after cap changes are contaminated by settling and the first window must be discarded
559. Apple Silicon inference power measurements (B+ peer-reviewed, direct powermetrics): M4 Pro GPU power during sustained 7B inference only 115-167 mW average-peak — decode being bandwidth-bound means GPU compute barely engages on unified memory; energy-per-token work must account for the memory subsystem, not compute units
561. AMD CDNA3 inference energy characterisation (A- peer-reviewed SC25): efficiency ordering is concurrency-dependent and non-obvious — MI300X wins at concurrency 1-2, MI325X variants above 8; single-number GPU efficiency comparisons are meaningless without stating the operating point
562. cross-accelerator energy methodology (B+ multi-platform controlled): energy-per-token spans 100x across accelerator families for the same model; coarse sampling requires looping benchmarks, and assuming constant peak power overestimates — harness design directly shapes energy conclusions
572. filesystem power/performance trade-offs (A- peer-reviewed): ext4 competitive throughput with up to 65% lower power than XFS/Btrfs in some workloads; filesystem choice is a measurable power trade even on identical NVMe — but marginal for inference where weights load once then mmap
578. XDNA2 NPU vs Radeon 890M inference (A- controlled 288-request study): Vulkan iGPU median request duration 4.9-49.2% lower across ALL twelve comparisons; NPU lower power but not consistently lower energy — runtime maturity dominates the silicon label
583. kernel security energy/performance divergence (A- peer-reviewed RAPL): retbleed IBPB cost 0.4% runtime but SAVED 7.1% energy — mitigations not uniformly costly; performance-only measurement misjudges them
591. irqbalance decision quality (A- Bayesian factor analysis): sometimes assigns six ring buffers of one interface to the same CPU while others idle — daemon IRQ placement is statistical, not a guarantee
602. host-side NVMe power management (A- peer-reviewed instrumented): fixed idle timeouts wrong abstraction — device-calibrated control cuts power 34.9% AND exit-latency 61.5% simultaneously; the trade is structureable but OS defaults don't structure it
603. SSD power-cap asymmetry (A- peer-reviewed multi-device): random-write tail latency inflates up to 6.19x at aggressive caps while reads unaffected at low queue depth — weight loading tolerates caps, writeback does not
604. C-state wake latency on bursty workloads (A- warehouse-scale): deep idle saves 80% idle power but mispredicted sleeps add wake latency to the critical path — inference serving is exactly a bursty workload; tension is intrinsic
613. decode memory-bound but NOT bandwidth-limited on fast GPUs (A- 44-cell cross-GPU): R_floor 0.7-0.8 on L4 but 0.21-0.31 on H100 — fixed overheads dominate on fast hardware; the bandwidth-roofline framing is correct on low-end and wrong on high-end. CUDA Graphs capture much of the gap
625. GB10 clock-cap two-node measurements (A- controlled sustained with drift-check): 2200 cap — thermals 90→78C, power -36%, decode within noise, prefill +3.9%; decode-only benchmarks wrongly report caps as free; stock is ~2455 not the 3003 spec
626. GB10 clock curve seven-arm sweep (A- 21 runs repeated arms): 1900MHz measured knee saves a quarter of energy for 4% time; below it energy STOPS falling and rises at 1600 — the efficiency curve is non-monotone
628. edge inference battery ceiling (B+ controlled honest framing): laptop inference on battery sits at ~35W soft ceiling — 45% of TGP; battery benchmarks measure power management, not the GPU
637. governor efficiency inversion (B+ upstream controlled): performance governor sometimes BOTH faster and more efficient — frequency switching has energy cost; perfgov wins tbench 1.58x on Rome. Efficiency claims invert naive expectations
638. governor-driver interaction matrix (B+ upstream controlled HWP matrix): outcomes depend on governor x driver-mode interaction, not the governor alone; proposed improvements measured worse in both performance and efficiency
647. on-die ECC costs (A- HPCA controlled): 2-3% performance, 4-14% DRAM energy — DDR5 mandatory on-die ECC is not free; energy cost proportionally larger
648. bandwidth efficiency vs capacity (B+ peer-reviewed analysis): effective utilisation diverges from nominal as parity/refresh/ECC consume the channel — corroborates 84-90%-of-spec real-hardware measurements
657. RDNA4 undervolt dose-response (B- controlled quantitative): voltage does not work independently of power limit and frequency — the knobs interact; moderate -135mV costs 3.6% score for -14.75% power. Per-chip variance requires per-card search, validating the undervolting prohibition
658. RDNA4 sweet-spot measurements (C+ single-card honest method): voltage reserve removal gains 7.7% efficiency at same compute — but correct search is per-card and hours-long; cannot be automated generically
661. inference energy methodology (B+ controlled): energy-per-token must aggregate across full jobs not instantaneous power — small-batch inference is energy-inefficient in ways instantaneous power hides
662. production inference energy synthesis (A- peer-reviewed): per-query energy across independent deployments falls in a consistent band — inference energy now constrained by production evidence
663. non-GPU system power share (A- 100-run component measurements): motherboard/storage/fans/conversion losses are 20-25% of total — GPU-only measurements miss a quarter of the energy budget
664. steady-state energy methodology (A- production-grade): energy per token meaningful only in batch-saturated steady state — ramp-up/drain distort
667. phase-change thermal material (B- long-term comparison): 3K cooler while +82MHz higher clocks AND +9W power AND slower fans — thermal quality compounds in every direction
673. amd_pstate mode matrix (B+ exhaustive cross-product): the ACPI platform profile dominates performance, power, and efficiency more than governor choice; schedutil unexpectedly BEATS performance governor in active mode — governor folklore does not generalise across pstate modes
682. inlet temperature efficiency loss (A- controlled statistics): every server loses 1-2% efficiency from 20C to 30C inlet — small ambient differences produce measurable shifts
687. IO latency depends on CPU (A- controlled): CPU-busy machines degrade IO tail latency even with idle devices — cross-domain interference channel
696. utilisation-latency coupling (B synthesis): tail latency inflates nonlinearly near capacity — utilisation targets ARE latency targets; serving capacity needs headroom
709. throttLLeM frequency throttling (A- controlled SLO-constrained): 36.3% higher energy efficiency meeting latency SLOs, up to 44.3% tokens per joule — frequency is the reliable control
710. power capping reactive (A ASPLOS production-informed): prompt-phase peaks exceed caps because enforcement lags; frequency locking reliable — 30% more servers deployable via oversubscription
711. inference power headroom (A production cluster data): clusters never sustain nameplate power — provisioning to nameplate wastes capital
712. cap enforcement lag (A- controlled): capped GPUs spike past caps in prompt phase; cap readings understate true peaks
714. core sleep dominates interrupt latency (B+ controlled): idle power management directly conflicts with latency-sensitive networking
721. motherboard vendors ignore power limits (B+ controlled review): boards ignore Intel PL1/PL2/Tau and even the 70C thermal condition — sustained performance is a board-vendor decision not a chip spec
723. undervolting raises sustained performance (B+ controlled): 15% more sustained performance on thermally-limited laptops — voltage reduction converts directly to frequency headroom
726. ECC metadata overhead (A- analysis): SEC-DED costs 12.5% extra memory — reliability costs real capacity and bandwidth
734. batch knee at 128 (B+ controlled): throughput improvements plateau around 128 for most models — capacity advice must find the knee per model
736. tail determines experience (B+ production traces): P99 under trace-driven load is the capacity measure; averages hide queue collapse
738. undervolting soft-error dimension (A peer-reviewed): reduced voltage margins increase soft-error susceptibility — validation requires correctness testing not just stability
739. RDNA3 undervolting curve-based (C+ practitioner consensus): classic offset undervolting ineffective on RDNA3 — older-architecture guides mislead
741. saturation workload-dependent (A- controlled): long-context saturates at 100-200 vs 500 concurrent — capacity numbers without workload context meaningless
744. bandwidth-bound architecture-independent (B+ synthesis): H100 and MI325X both saturate on memory with idle compute at scale — the decode-not-bandwidth-limited finding applies to single-user scenarios, not saturated serving
754. kernel improvement with lower power (A- controlled): 24% faster at 83% power across generations — kernel upgrades the rare free lunch
761. C-state idle power measured (A- peer-reviewed): core C-states save up to ~80% processor power idle — largest single idle lever; package states add savings at exit latency
762. C-state harm load-dependent (A- controlled): 2x tail latency at low RPS but ~20% power saving; harm diminishes with load — neither always-on nor always-off universal
766. MoE-CAP trilemma (A NeurIPS): systems optimise two of cost/accuracy/performance sacrificing the third — no dominant configuration exists
789. idle P8 thermal trade (B+ ten-week production): 44W idle saving but hot-idle cards throttle 13% within one prefill — idle policy determines sustained clock ceiling
801. PSU efficiency peaks at 50% load (A certification): lightly-loaded oversized PSUs waste 4-8% in conversion — right-sizing is an efficiency measure
802. conversion losses invisible to telemetry (A- certification): even Titanium loses 4% peak, lower tiers 10-20% — wall measurement required for system energy
803. no-load PSU draw (B+ certification detail): 6.5kW supply draws 15.64W idle — provisioning headroom has constant cost
814. small-model efficiency paradox (B+ peer-reviewed): 256M draft 22x slower than expected — fixed costs dominate when compute shrinks
816. engines capture 85% of bandwidth (B+ controlled): memory-path efficiency varies by engine — first-order decode variable independent of hardware
820. fan power history (A- peer-reviewed): pre-2005 fans 10-20% of server power, modern PWM 2-4% — control quality determines cost
821. fan consolidation halves power (A- rack experiments): larger shared fans save 50-54% — airflow consolidation is architecture-level saving
822. cooling 3% of server power (B+ direct measurement): nonlinear in utilisation — must enter realistic power profiles
823. fan speed power proxy (B- characterisation): aggressive thermal curves cost measurable power beyond the compute they protect
824. airflow rate drives power (B+ 12-unit): consumption rises with airflow independent of CPU — thermal headroom is not free
825. undervolt plus overclock best (A peer-reviewed): efficiency optimum off default in BOTH dimensions — 18% gain at low voltage high clock
826. undervolt margins temperature-dependent (A- controlled): correctness fails above 70C at aggressive undervolts — idle-temperature validation worthless
827. energy valley mid-frequency (A- multi-GPU): datacenter GPUs save 18-28% inference energy at middle clocks — corroborates VF floor evidence
833. NVML temporal resolution (A oscilloscope-validated): accurate only at 200ms+ timescales — decode-level power dynamics below resolution
834. NVML samples 25% of runtime (A 70-GPU SC): A100/H100 sensor sampling sparse — energy numbers carry architecture-dependent artifacts
836. hardware-software resolution gap (B+ methodology): 1MHz oscilloscope versus 10-100ms sensors — all in-process power is filtered reality
845. thermal time lag exploitable (B+ measurements): capacitance buffers transients — cyclic boosting with cool-down intervals possible
850. fleet fragmentation 22% (A fleet-scale): a fifth of memory capacity lost to allocator behavior — invisible to application accounting
859. refresh highest-current DRAM operation (A multi-vendor): 72-89% of spec across vendors — dominant power cost invisible to activity models
860. refresh doubles at high temp (A peer-reviewed): DDR3 doubles at 85-95C — memory power temperature-dependent even when idle
861. retention-aware refresh (A- peer-reviewed): most rows retain far longer than worst-case — uniform refresh wastes power on weak cells
862. self-refresh keeps refresh energy (B+ peer-reviewed): memory power floors structural even in sleep states
863. temperature-power measurement difficulty (B- negative result): active loops mask leakage — infrastructure shapes what can be observed
867. MoE memory multiples (B+ measurements): 3-8.6x dense memory — capacity cost is the price of sparse compute
880. capacity cliff sharp (B+ traces): latency explodes without bound past capacity — headroom is binary protection
886. DVFS 23% worse under power caps (A controlled): budget distribution wrong-by-default — corroborates memory-clock-first evidence
887. power capping microsecond-oscillatory (B reverse engineering): effective frequency time-multiplexed average not stable clock
888. tensor-core TDP insufficiency (A- controlled): better kernels hit TDP more — optimisation moves you into power-limited regime
898. idle-to-boost milliseconds (B+ cross-platform): ~5ms even with hardware control — short bursts finish before full boost
903. workload-aware policy 8-24% better (A- production): matters most when capacity constrained
904. cache hierarchy capacity-relative (B+ production): when HBM fits, tiering adds little — value workload-size-dependent
909. token energy accounting mismatch (A decomposition): per-token falls while total rises — efficiency metrics can mask increasing consumption
911. MoE fixed energy amortises (B+ controlled): disadvantage is a low-concurrency artifact
912. unmetered 20-25% of power (A- decomposition): component telemetry misses a quarter of wall power — accounting understates cost
925. production arrivals bursty (A peer-reviewed): CV over 1 with no universal distribution — Poisson capacity planning wrong
926. burstiness non-stationary (A- production): shifts between bursty and stable across days — capacity must handle regime change
927. diurnal extreme shifts (B+ production): utilization strongly time-varying — idle power management large real impact
934. decode cycles increase with frequency (A- validated): fixed memory time spans more cycles — frequency dimensionally incapable of helping
935. frequency-energy non-monotonic (A- peer-reviewed): high frequency can reduce total energy via static savings — both extremes can beat the middle
936. SRAM leakage dominates static (B+ analysis): on-chip capacity an energy cost independent of use
955. ECC 12.5% metadata capacity cost (A- production): protection not free capacity-wise
957. batch-1 wastes most GPU (B+ controlled): 1669 idle cores, 65% utilisation — concurrency unlocks 24x
972. power cap illusion decode (A four-architecture): decode draws under half TDP — caps never engage, cosmetic for the dominant phase
973. SM locking recovers 32% decode energy (A controlled): power down without slowing — flagship confirmation of locking over capping
985. governor decisions measurably wrong (A controlled): load metrics misleading — workload-aware saves 18% energy without performance cost
986. HWP power QoS violations (A serving measurements): 12.2% savings with 3% violations versus 10.9% with 0.01% — control quality determines trade
992. activation energy per access (B measurements): memory energy depends on pattern efficiency not just bytes
997. leakage super-linear in temperature (A- validated): 30C affects 30%, voltage exponential — thermal state compounds power through leakage
998. leakage toward half of power (A- technology analysis): idle floors structural and rising — clock gating cannot remove
999. dynamic power voltage-squared (A foundational): frequency-only capping yields linear savings — why DVFS pairs them
1000. leakage spatially nonuniform (B+ analysis): hotspots leak disproportionately — thermal-power feedback loop localised
1006. GPU demands exceed 1000A (B+ vendor analysis): power delivery a first-order scaling constraint
1014. storage order 3-6x small models (A- controlled): layout determines fetch efficiency when overheads dominate
1016. bit-width vector constraint (B+ implementation): 3-bit needs bit-slicing — arithmetic savings eaten by access inefficiency
1033. memory latency nonlinear (A controlled): 3x at 50% load, p90 7.1x at 60% — queueing starts at 20% in tails; idle latency meaningless under load
1041. parking tax cross-architecture (A statistical): +26-67W context overhead, VRAM slope zero — over 99% context confirmed across architectures
1042. context raises idle clocks (A- controlled): 120-345MHz bare versus 1410-2520MHz with context — context existence defeats idle states
1043. HBM idle power substantial (A- real-chip): measurable fraction independent of access
1048. idle draw wide spread (C+ community): 23-40W same model — configuration-dependent even at stock
1062. engine energy spread 25x (A controlled): vLLM 0.143J versus Transformers 3.658J per token same hardware — software dominates hardware power optimisation
1064. GPU roughly half energy (B+ measurements): CPU significant minority — host power optimisation matters for total energy
1065. Apple inference milliwatt scale (B+ powermetrics): GPU 30mW idle to 115-167mW sustained — remarkably small absolute power
1068. energy needs 100 runs (B+ methodology): single-run energy is noise — measurement burden exceeds performance studies

## Clock and frequency evidence — waves 504-1068 (2026-12-24)

535. ThermE sustained-inference throttling (A- controlled chamber, 150-minute traces): first GPU reduction at 22 minutes/98.56C, TTFT degrades to 2.43x over 45-150 minutes, and frequency recovers only after RESTART — a throttled machine may stay slow after load ends, confounding before/after comparisons
565. memory-clock as first-order DVFS state (A- deployed measured governor): stepping memory clock 665.6 to 204 MHz raises latency +163-224% for EVERY workload including L2-resident compute — even DRAM-free kernels slow several-fold; EMC-blind DVFS misses 25-28% of deadline cycles vs 0.9% EMC-aware. Validates the prohibition on persistent memory-clock locking with measured cross-workload costs
579. CORE unified mobile scheduling (A- MLSys peer-reviewed): mobile LLM inference mis-served by default governors — CPU/GPU/memory-interconnect frequencies must be coordinated jointly; memory-interface frequency is first-order even on mobile
580. Linux measurement methodology (A- widely cited): reproducible benchmarking requires isolcpus (CPU0 excluded), HT off, pinned frequency — and the warning: pinned clocks are a MEASUREMENT methodology, not production tuning
581. benchmark variance guidance (B+ vendor docs): frequency scaling, shared-cache effects, neighbour processes contaminate results — controlling the environment matters as much as repetition count
599. MGLRU characterisation (A- IISWC controlled): vs Clock LRU highly variable across configurations; parameter tweaks no panacea — reclaim tuning is system-specific, validating read-only posture
621. tuned profile composition (B+ vendor production bundles): throughput-performance changes a dozen interacting knobs as one unit — swappiness, readahead, THP, governor, scheduler granularity; adopting bundles wholesale imports workload-specific decisions
650. tiered memory beyond hotness (A OSDI): hotness is the wrong metric — amortised offcore latency predicts true impact, beating hotness-based tiering up to 12.4x; frequency-based kernel policies misplace data
665. thermal interface degradation dataset (B+ controlled pre/post): paste aging degrades hotspot, fan behaviour, sustained clocks, benchmark performance — a two-year-old machine benchmarks slower partly because hardware aged
674. amd_pstate mode semantics (A vendor kernel docs): active mode hardware picks frequency within OS bounds given a hint — the same governor name means different things per mode; tooling must read mode before setting policy
675. amd-pstate schedutil poor decisions (B+ Phoronix): distro-default scaling produced much lower performance at times — defaults are not validated optima
676. governor comparisons need mode context (B synthesis): contradictory community governor evidence traces largely to unreported pstate-mode differences
681. thermal chamber study (A controlled -10C to 60C): servers throttle CPU frequency, memory bus speed, and ECC escalation invisibly as ambient rises — thermal protection activates well within rated envelopes
755. multi-GPU P8 memory-clock trap (B+ controlled A/B): memory clock pinned at 405MHz yields 7 tok/s vs 108.7 locked — memory clock THE decode lever; core locking alone only 15.1
756. utilization misleading under clock collapse (B+ measured): busy-looking GPUs deliver 15x-reduced throughput in P8 — clock state must precede utilization interpretation
757. prefill masks decode clock state (B methodology): default benchmark structure wakes GPUs before decode measurement — 67 reported vs 7 actual
758. decode compute-frequency insensitive (A- controlled): academic confirmation memory clock not SM clock is the decode control
759. governors need memory-clock state (B+ controlled): DVFS controlling only core clock misses the binding decode constraint
792. maximum-performance setting ineffective (B+ negative measured): Windows driver preference does not change CUDA P-state — only locked clocks or keepalive work
818. swap viability frequency-bound (B+ production): every switch pays a full cold start — NVMe seconds, network minutes; weight location decides economics
828. consumer curve shape differs (B+ controlled): 2080Ti benefits from higher clocks without the datacenter cliff — VF guidance cannot transfer across families
866. decoder temporal locality (A- analysis): experts stay active consecutive batches — frequency-based caching effective
868. LFU beats LRU 84% (A- multi-hardware): expert popularity stable-frequency — cache replacement policy first-order
884. frequency retention waste (A- controlled): max clocks 20s+ after use or indefinitely with CUDA context — 20-50W pure waste
897. frequency transition time-dependent (A 20k samples): 38.7us initially then periodic 69-272us — neither instant nor constant-latency
899. frequency behavior OS-dependent (B cross-OS): Windows significantly more variable — cross-OS guidance cannot transfer
917. turbo duration EWMA-determined (A- multi-arch): boost is workload-history-dependent — non-stationary even for identical work
933. decode frequency-insensitive confirmed (A full sweep): 180-2842MHz flat on Blackwell — phase asymmetry fundamental
965. mobile DVFS 100-600ms (A- device measurements): tens of frames per transition — management timescale mismatched to workloads
966. regulator technology DVFS floor (A- analysis): microseconds off-chip versus nanoseconds integrated — five orders of magnitude
967. reactive DVFS fundamentally lags (A- peer-reviewed): prediction required — corroborates reactive-versus-locking at hardware level
968. ring buffer async staleness (B documentation): utilisation signals lag execution — DVFS decisions on stale state by construction
975. memory clock independent DVFS domain (A- multi-SKU): separate lockable points — clocks not one dimension
982. tail mitigation active-response (A- production): reissue, incomplete results, boost laggards — tails cannot be configured away
987. userspace governor overhead (B+ measurements): sysfs actuation cost eats benefit — control paths have their own cost
1029. turbo benchmarking errors 8% (A demonstration): every uncontrolled measurement an artifact of duration and history
1030. processor frequency variance 16% (A four-machine): no two identical chips perform identically — cross-machine noise inherent

## Thermal evidence — waves 504-1068 (2026-12-24)

536. edge sustained-load thermal degradation (B+ multi-platform controlled): iPhone 16 Pro loses ~40% of peak throughput within three iterations, S24 Ultra ~15% over 20 — thermal management supersedes peak compute within minutes; short benchmarks systematically overstate sustained throughput
627. thermal-aware scheduling (A- peer-reviewed RTX 4090): throttling is ambient/cooling-regime-dependent; thermal-aware scheduling gains 20-31%; cooling headroom is a first-order variable
668. thermal aging invisibility (B methodological): degradation visible only through consequences — long-term assessments must control for hardware aging
683. thermal protection undocumented (B+ analysis): server manuals purposely vague about when throttling activates — only direct measurement reveals hidden thermal costs
846. sensor displacement (B controlled): temperature not proportional to activity — spatial and temporal displacement both matter
847. thermal constants scale-dependent (B- analysis): fine versus coarse intervals differ — single-constant models approximate
848. die spatial variation (B design analysis): hotspot locations design-dependent — thermal protection inherently conservative
916. sustained thermal degradation (A- long-run): 16 to 10 fps over 1000s — short benchmarks miss the steady state entirely
918. thermally adaptive benchmark pitfalls (A- methodology): results depend on starting thermal state — systematic bias in short benchmarks
919. modest cooling eliminates throttling (B+ comparison): fan hysteresis unlocks sustained envelope — headroom cheap relative to cost
980. tail fan-out arithmetic (A production): p99 of n-way needs p99.99 of individuals — requirements amplify quadratically
981. tail linear in fan-out (A- mathematical): each parallel dependency linearly inflates end-to-end tails
983. fan-out tail explosion measured (A- sweep): median 9x but p99 19x across 56 subscribers — tails first
1063. unmonitored 20-25% (A- methodology): motherboard fans conversion losses — component-sum studies miss a quarter of wall draw

## Quantization evidence — waves 504-1068 (2026-12-24)

515. Ollama K/V context quantisation (B implementer-authored, reproducible): Q8_0 halves context VRAM with minimal quality impact, Q4_0 cuts to a third with noticeable loss — engine-environment-owned, advisory-only
545. dequantization penalties on prosumer GPUs (A- peer-reviewed): on RTX 3090 without native INT4, interactive 4-bit decoding is 1.3-2.2x SLOWER than FP16 despite 2.4x less VRAM — kernel-design-dominated, not hardware; naive bandwidth arithmetic overstates quantisation wins where low-bit kernels are immature
633. KV-quant three-way trade on Graviton (A- controlled sweep PMU): prefill roughly DOUBLES at 8k+ but decode DROPS — the GPU free-win folklore does not transfer to CPU; dequant costs the decode critical path
635. llama.cpp quantisation unified evaluation (B+ controlled): gains come primarily from reduced memory-bandwidth pressure — largest where bandwidth binds
636. 8-bit KV on Apple Silicon (B+ controlled): platform-specific quantisation economics differ from CUDA and ARM server — hardware-dependence corroborated
666. GA102 repaste quantified (B+ multimodal 450-channel): hotspot reductions up to 18.1C and VRAM junction up to 16.0C — identical-spec machines can differ by double-digit degrees
729. zram cost quantified (B+ controlled): memory footprint -32.9% but fault time 3ns to 38ns with 53% more faults — compression taxes every access
745. quantization large-scale empirical (A 500k evaluations): FP8 lossless at all scales, INT8 loses 1-3%, but best format is deployment-dependent — quantization is a deployment decision not a quality decision
746. quantization long-context catastrophic (A systematic): 4-bit drops up to 59% on long context, model-dependent on the same method — Llama 70B -32% where Qwen 72B robust; short-context benchmarks understate harm
748. quantization method x model x task interaction (A- analysis): no uniformly safest method — generic quantization advice unfounded
815. decode reads 83-88% of time (A- byte accounting): quantised size ratios translate directly into rate ratios — decode arithmetic is memory arithmetic
871. GGUF mmap alignment requirement (B implementation): format layout determines zero-copy feasibility — format design is memory-hierarchy design
889. quantization TG kernel-dependent (A- full ladder): monotonic but nonlinear — Q5 slower than Q4; byte counts cannot predict ranking
890. prefill U-shaped in quantization (A- controlled): F16 fastest prefill — phase-dependent preferences mean no single optimal format
891. FP16 bandwidth anomaly (B+ profiling): dequant-free execution beats lower bits — dequant is real arithmetic not free
969. mixed batch interference quantified (A controlled): 250ms versus 15ms, kernels 10x, TBT 8x — co-scheduling phases measurably destructive
991. precision-aware placement (B+ simulation): quantised layouts interact with bank structure — placement below application layer
1012. dequant persistent bottleneck (A peer-reviewed): significant at ALL batch sizes — HBM-integrated removal cuts latency 83% proving the tax size
1013. weight byte floor per token (A- floor analysis): large models within a fifth of floor, small far — small-model decode non-bandwidth-dominated
1015. LUT access pathology (A- kernel analysis): scattered lookups degrade memory subsystem — quantisation creates micro-architectural costs

## Serving-system evidence — waves 504-1068 (2026-12-24)

504. CFS bandwidth throttling (A- peer-reviewed): CPU limits degrade tail latency 5x even at unchanged utilization — throttling adds up to 100ms dead time per period boundary; inference containers should use weights not hard quotas, validating the resource-policy design
505. THP both-directions production evidence (B+ multi-measurement): always-on cut TLB misses 6x for a large-heap JVM but databases disable it — direct compaction in the fault path causes sporadic 100ms-to-5s stalls; explains the project tiering exactly: deliberate application opt-in helps, system-wide forcing hurts latency-sensitive fault paths
512. allocator arena contention literature (B peer-reviewed): caching allocators cut DNN inference latency ~20% average through reduced syscall and contention costs — engine-environment-owned, corroborates the allocator measurements without adding integration surface
517. Redis THP fork/CoW latency evidence (A- vendor documentation + measured): fork-persistence through hugepages CoW-copies nearly the whole process memory — 0.25ms per 2M hugepage fault measured; workload-specific mechanism that doesn't transfer to inference engines, confirming the madvise-tiering for mixed workloads
519. vLLM sleep-mode production measurements (B+ controlled): level-1 sleep freed 11.5 GiB of GPU but host memory rose 14.1 GiB — more than the card freed; the memory moves, it doesn't vanish. Wake 0.8s L1, 2.0s L2 warm, 16.9s cold
521. Strix Halo speculative-decoding draft-depth interaction (A- controlled, sharp optimum): model-card DFlash depth n_max=15 causes a 2.5x slowdown on bandwidth-bound hardware (8.1 vs 20.55 tok/s); n_max=3 gives 1.36x — speculative defaults tuned for compute-bound datacenter GPUs invert on unified memory; engine-owned, advisory-only
522. UMA carve-out enlargement null result (A- controlled): enlarging the dedicated-VRAM carve-out does not improve throughput on Strix Halo unified memory and would starve the host OS — directly validates the refusal to automate BIOS carve-out changes; the community-standard advice is measured-null on the hardware it targets most
523. macOS mlock/cold-start null result (B+ multi-operator reproduction): first query ~5x slower even without prompt cache; --mlock keeps memory wired but has zero measurable latency effect — cold-start cost is not paging, unexplained upstream; wired-residency effects are subtler than the simple story
524. MoE pinned-expert crossover curve (B+ frozen traceable data): pinned-expert serving doubles concurrent users only above a ~2-3x RAM-to-model ratio — advantage gone by 1.8x, tie at 0.9x; memory-ratio thresholds decide whether tiering strategies pay at all
528. AWS EKS hugepage guidance for ML (A- vendor documentation): a single 1GiB hugepage replaces 262,144 4KiB entries — TLB pressure is an unpredictable-latency source for large-footprint model servers; explicitly not universal since pinned memory is unavailable to other workloads, reinforcing the madvise-tiering
531. swap-induced tail latency in LLM serving (B+ controlled peer-reviewed): regulated memory pressure experiments show swap activity and disk wait correlate with tail-latency amplification — swap on a serving machine is a measured tail amplifier, corroborating the memory-pressure diagnostics
539. memory-reclaim impact on latency-critical services (A- peer-reviewed): even with sufficient memory, OS reclaim severely degrades tail latency — eliminating reclaim impact cuts p99 by up to 92% and raises throughput up to 4.75x; reclaim pressure is invisible in average utilization
549. Linux I/O scheduler overhead characterisation (A- peer-reviewed): schedulers cost up to 36.7% throughput on modern NVMe — controllers implement internal scheduling for thousands of in-flight requests, so kernel reordering is a second uncoordinated layer; relevant to mmap-streamed inference where storage throughput bounds cold decode
555. earlyoom swap-threshold calibration on DGX Spark (B+ production operator experience on target hardware): stock earlyoom triggered during vLLM startup initialisation peaks that swap would have absorbed — transient startup allocation differs from steady-state leaks, and over-eager killing costs availability; widening the threshold fixed it
557. goodput-centric serving benchmark (B+ controlled, reproducible): peak goodput across six serving stacks spans 15.7x driven almost entirely by batching policy and KV management while TPOT varies only 2.5x on the same hardware — serving throughput is dominated by engine software, not hardware
558. large-batch decode scaling measurements (B+ peer-reviewed): throughput rises only 33.8x at 256x batch — 7.8x short of linear; decode dominates at all batch sizes with prefill under 5%; batch scaling saturates memory bandwidth well before compute
560. production Apple inference engine comparison (B+ peer-reviewed comparative): MLX saturates GPU >90% with low CPU and ~12ms p99 — engine behaviour differs fundamentally across five engines on identical hardware, corroborating engine-dominance on Apple Silicon specifically
570. BBR production deployment evidence (A- production at scale): 2-25x throughput over CUBIC across Google's B4 WAN, up to 133x on a lossy intercontinental path once buffers stopped masking it — buffer sizing confounds congestion-control comparisons
571. congestion control workload-dependence (A- controlled multi-workload): Cubic wins aggregate throughput at high parallelism, BBR single-stream — no universal best even in one datacenter, validating no-automation for network tuning
576. EEVDF latency evaluation (B+ controlled synthetic + real-world): improves tail latencies over CFS but median sometimes regresses — the kernel 6.6+ default trades median for tail; scheduler outcomes workload-specific
577. EEVDF tunable sensitivity (B+ upstream measurements): input latency 206ms with eligibility vs 104ms with 6ms base_slice — a 2x swing from tunables within one scheduler; tunables dominate scheduler choice
587. the ingestion tax (B+ controlled framework analysis): file-backed weights carry framework-level ingestion costs; memory-path choices in the framework dominate what the OS can do — engine-dominance corroborated
590. IRQ affinity tail latency (A- peer-reviewed controlled): irqbalance OVERRIDES manual affinity harmfully; dedicated-core IRQ affinity gives lowest tail latency for latency-sensitive services — but configuration is workload-specific
592. calibrated interrupts OSDI (A top-tier venue): interrupt timing is a latency/throughput trade by design; default heuristics are not inference-aware — corroborates the NVMe coalescing mechanism
594. CPU interference collapses serving (A- controlled vLLM H100): colocated pbzip2 drops throughput 3.8x and inflates P99 TTFT up to 139x despite GPU inference — strongest academic corroboration for protect-target co-location protections
598. Android MGLRU evaluation (B+ production measurements): kswapd CPU halves and direct-reclaim count falls 81%, but super-high-latency reclaims rise 513% — improvements redistribute into rare-but-worse stalls
600. production MGLRU imbalance (A SIGOPS ATC 30K device-hours): stock MGLRU reclaims imbalancedly across memcgs hurting tail latency; reclaim correctness is active research frontier in 2026
605. Redis THP fork-latency documentation (B+ vendor measured harm): fork-COW across huge pages replicates almost whole process memory — the canonical counter-example, but the harm mechanism is fork-specific not universal
614. mind the memory gap (A- controlled counter analysis): DRAM reads high but compute below 20% through decode; average utilisation below 50% at large batch — peak-vs-average divergence means spec arithmetic overestimates throughput
615. Limoncello prefetcher fleet study (A ISCA Google production): prefetchers increase memory latency at high bandwidth utilisation; disabling cut latency 15% and raised throughput 10% fleet-wide — the benefit inverts exactly in the decode-saturating regime
622. tuned throughput-performance measurements (C+ limited methodology): beats balanced on netperf but the bundle confound applies — no attribution to any single knob, exactly why per-knob evidence is the project standard
623. gKSM GPU memory dedup (A- controlled A100 cluster): multi-instance inference duplicates weights per instance; dedup requires driver-layer work since GPU memory lacks COW — engine/driver-owned, corroborating scope
629. same-hardware engine gaps (B+ controlled vendor-affiliated): gaps reach +51% and INVERT by workload shape — vLLM wins sharegpt, loses 11% at 30k context; rankings shift with host CPU. No universal engine recommendation exists
630. four-engine L4 comparison (B- controlled single-config): 87.5 to 59.7 tok/s spread (1.47x) same model same hardware; memory footprints 14.3-20.4GB — engine dominates throughput AND memory
631. expert-parallel within-engine gap (B+ controlled): EP vLLM loses up to 39.7% to non-EP at long shapes — parallelism strategy within one engine is first-order
632. TGI memory/throughput trade (B- controlled): least memory but slowest — the trade is engine-architectural, not hardware
634. KV quality-memory frontier (A- controlled paired CIs): perplexity-preserving compression is NOT behaviour-preserving — perplexity slightly improves while GSM8K falls 2.81 points; likelihood-behaviour mismatch measurable
642. Tux database networking (A- VLDB multi-system): kernel-bypass improves throughput 2.3x and p99 4.7x but requires application-specific transport — largest benefits where the application cooperates
644. io_uring batching limits (B+ peer-reviewed analysis): async batched submission reduces crossings but leaves structural copies between storage and network — gains are engine-implementational
646. ECC performance overheads (A- ASPLOS controlled): only ~1% with ECC DIMMs, most applications under 0.5% — reliability costs almost nothing in throughput
654. PSI unreliability before stalls (B- detailed field report): memory-pressure signals barely rise before the stall — too small for reliable thresholds; multi-signal detection needed, validating MemAvailable-based watchdog
659. distributed inference compute-not-wire (B+ heterogeneous cluster): per-node compute governs throughput, not the activation wire — removing a network hop measured slightly SLOWER; latency effects dominate bandwidth arithmetic
669. speculative decoding illusion analysis (A- systematic controlled): gains shrink and invert as batch grows — verification dominates when compute-bound; acceptance rate does NOT predict benefit, the draft/target cost ratio does: 81% acceptance still loses when the draft costs 37.5% of a forward pass
671. verification dominates at scale (A- systematic): speculative decoding is a small-batch technique — serving at scale can lose throughput to it
685. IO scheduler characterisation (A controlled 3.4M IOPS): on modern NVMe schedulers are a latency-throughput-CPU trade-off with no universal winner — Kyber throughput near none, BFQ/mq-deadline distinct CPU costs; defaults not validated optima
694. end-host queueing dominates tail (B+ peer-reviewed): server queue waiting is a major tail-latency contributor — TCP flow control oblivious to application load
695. RTT congestion signal (B+ SIGCOMM production): NIC microsecond RTT measurement estimates switch queueing — application latency reflects in-network state invisible to host tuning
705. memory.high direct reclaim stalls (A- production plus kernel fix): container memory limits inject synchronous reclaim into allocation paths causing SLA misses — limits silently tax tail latency before any OOM
713. coalescing disable halves throughput (B+ peer-reviewed): zeroing interrupt coalescing collapses small-message rate 2x — per-interrupt CPU dominates at high packet rates
716. network tuning LAN-only (B vendor testing): low-latency network modifications produce very poor WAN results — path-dependent advice
717. writeback dirty-page stalls (B+ controlled): database stalls exceed 40-80 seconds when writeback triggers — dirty-page writeback is a tail-latency landmine
718. writeback tuning inverts across filesystems (B+ controlled): dirty_bytes helped ext3 4x but halved XFS throughput AND raised latency; filesystem choice dominated at 3x throughput 6-25x latency
720. writeback tradeoff inherent (B+ controlled): latency-improving tuning costs 10-15% throughput — buffering writes IS the throughput optimisation
733. batch throughput plateau (A- controlled H100): 33.8x throughput at 256x batch with 6x execution slowdown — memory bandwidth saturates; batch scaling strongly sublinear
735. dynamic batching modest (B+ controlled): memory-aware scheduling gains only 6.5-8.2% — big levers are elsewhere
749. scheduler metrics framework (B+ practitioner): throughput, latency, tail latency need different optimisations — averages can worsen tails
750. task-chain delay accumulation (B+ analysis): interactive experience is a chain-tail phenomenon — per-task scheduling quality does not predict chain latency
763. C-state latency methodology (A- tracepoint-controlled): exit latency is C-state x P-state dependent — fixed-cost assumptions invalid
764. deep sleep harms microsecond workloads (B+ analysis): sleep harm scales with exit-to-service-time ratio — worst exactly where latency matters most
767. expert routing determines bandwidth (A- analysis): batch composition sets the bandwidth footprint — MoE decode bandwidth input-dependent
773. cache partitioning tail isolation (A OSDI): CAT way-partitioning protects microsecond latency SLOs without complex controllers
777. SSD field study 2M drives (A large-scale): median 0.36 DWPD — most drives die of age — but 7% exceed 3 DWPD where endurance binds; write-intensive workloads land in the tail
780. LLM serving write amplification (B+ trace-driven): flash-backed inference tiers wear drives — serving lifetime is a wear-management concern
787. hugepage allocation failure after migration (A- analysis): latency cost sunk regardless of outcome — fragmentation makes allocation cost unbounded
791. keepalive kernel engine fix (B+ merged engineering): tiny sleep kernels keep driver active — engines absorbing system-policy functions
798. compression lengthens outputs (A- empirical): behavioural side effect invisible in perplexity can negate latency gains — compression is behaviour-modifying
804. disaggregation sustainable-rate gains (A- production traces): 3.6-7.8x higher sustainable rates — phases interfere when co-located; architecture dominates tuning at scale
805. disaggregation cost-neutral (A- peer-reviewed): 2x hardware at 2x speed equals 1.4x perf-per-dollar — throughput-adjusted cost is the right denominator
806. KV transfer bottleneck (B+ controlled): disaggregation trades compute interference for interconnect pressure — benefits fabric-dependent
807. prefill-decode interference structural (B+ analysis): co-location costs both latency dimensions simultaneously
809. passthrough statistical equivalence (A- seven-platform TOST): inference throughput equivalent within 5% across all hypervisors with exclusive GPU — virtualisation overhead myths stale
837. cache contention 5x tail (A- controlled): CAT reduces but cannot eliminate — bandwidth contention is the harder residual
852. critical context length (A- formal): beyond 1.4K tokens 70B decode memory-bound at EVERY batch — production decoding never compute-bound at real contexts
853. critical batch thousand-scale (B+ formal): interactive use orders of magnitude below crossover — memory-bound by construction
873. calibrated interrupts semantic signaling (A OSDI): 35% throughput, 37% latency, 30% CPU — interrupt layer needs application intent
876. dedicated IRQ cores improve tails (B+ controlled): magnitude depends on NIC queue architecture — matters when threads share softirq cores
877. ORCA iteration scheduling 36.9x (A OSDI): batching granularity the original massive lever — algorithmic before hardware
879. serving progress layered (B+ synthesis): fix scheduling then memory binds — sequential bottleneck removal not single-fix
896. wear degrades latency first (B+ field): erasure-cycle errors cause retries — aging storage is a latency variable
901. cache effectiveness runtime-independent (A- statistical): 65-92% cached regardless of engine — workload-determined
905. compaction allocation latency (A- controlled): unmapping, flushes, copying synchronous — fragmented systems make allocation itself a latency event
907. fault handler descheduling (B+ analysis): memory-management and scheduler latency interact — cannot isolate
910. batching gain context-bounded (A- controlled): 6.31x at 512-context versus 1.17x at 4K — playbook context-dependent
913. launch-bound small-batch inference (A- controlled): 3268 launches per token — fusion plus graphs yields 11.26x at batch 1
914. 75% latency CPU launch (A- analysis): 740 kernels 3.4ms GPU versus 14ms end-to-end — host overhead dominates small batch
937. bandwidth knee at 60% (A controlled): latency linear then exponential past knee — small increases cause large jumps near saturation
938. transient contention amplifies (A- public-cloud): short interference causes large tail fluctuations through queuing dependencies
940. MIG tails beat MPS (A- benchmark): hardware partitioning buys predictability at utilization cost
948. CFS produces LCFS ordering (A kernel measurements): worst ordering for tails — default scheduling structurally tail-hostile
951. FCFS minimises variability (B+ theory): scheduling ORDER determines tails — fairness sacrifices tail performance by design
953. correctable-error avalanches catastrophic (A fault-injection): batch 2.5x slower, interactive up to 3746x — the REPORTING path causes the damage
954. error logging millisecond detours (A controlled): 700us software, 7ms firmware SMI per error — invisible latency injections
958. memory-bound not bandwidth-limited (A- analysis): latency-bound access not saturated streaming — independent corroboration
959. decode dominates all batch sizes (A- controlled): prefill under 5% even at maximum — serving optimization is decode optimization
960. intra-GPU disaggregation (A- design): phase conflict exists inside one device — partitioning a continuous spectrum
961. vLLM startup decomposition (A- instrumentation): 117s cold, compilation dominates — warm starts near zero; cold cost is compile-cost
971. stall-free batching possible (A- design): chunked prefill fills decode slack without pausing — interference a scheduling-design problem
984. tail predictable black-box (B+ validated): 15-20% accuracy — proactive mitigation possible
990. row-open policy latency-determining (A- peer-reviewed): hot rows dominate back-to-back access
993. generation cost super-linear (A systematic): per-token cost rises as output grows even in optimised engines — nonlinear economics with profitability threshold
995. generation length nondeterministic (B+ analysis): kernel floating-point variance — throughput not wall time for comparison
1001. serving software aging measured (A 36-hour): all deployments leak 1.8-157 KB/h — aging real everywhere, small monthly
1010. cross-zone 100x penalty (B+ controlled): topology dominates latency budgets before engine optimization
1034. bandwidth-latency coupling (A peer-reviewed): loaded latency hundreds of ns above lead-off — single-number memory specs fictions
1040. dedup fault costs at access time (B+ analysis): write faults copy — latency paid at access not scan
1044. greedy nondeterministic across hardware (A NeurIPS): GPU type, count, batch size all change outputs — deterministic settings not deterministic
1045. hardware config hidden variable (A- analysis): batch size in shared serving varies outputs — reproducibility needs pinning
1060. interference latency 45x (A cross-platform): unified contention dominates — worst for latency-sensitive sequential access

## Speculative-decoding evidence — waves 504-1068 (2026-12-24)

660. MoltenVK speculative 30x regression (B+ measured failure): translation-layer overheads feature-dependent and catastrophic — API translation is not free
670. acceptance-accuracy decorrelation (A- NAACL): token acceptance correlates little with task accuracy — speculative metrics measure the wrong thing
672. draft pretraining determines acceptance (B+ comparative): method rankings are model-family-dependent — universal speculative defaults wrong
812. draft-must-be-faster constraint (A- decomposition): a draft slower than target loses at ANY acceptance — framework overhead dominates small models
813. verification dominates speculative wall (A- decomposition): draft cheap wins even at 43% acceptance — echoing the scale inversion
996. speculative acceptance grows within responses (B+ controlled): repetitive structure accumulates — benefit position-dependent

## MoE evidence — waves 504-1068 (2026-12-24)

573. postgres-filesystems practitioner synthesis (B+ expert benchmarks): ext4/xfs differences ~10% — nice but not go/no-go; kernel version matters more than filesystem choice; stress-test benchmarks overstate differences vs production
765. Fiddler MoE expert placement (A ICLR): strategic CPU-GPU co-execution up to 11.57x beam search — inactive experts need no GPU memory; benefit scenario-dependent 10x
768. adaptive expert splitting (B+ controlled): offloading must respond to available memory — static tiering suboptimal
865. MoE activation imbalanced (A multi-domain): hot experts dominate, hot set varies by domain — uniform streaming assumptions fail
869. routing consistency varies (A- cross-model): not all MoE suit offloading — benefit is model-architecture-dependent

## DRAM and memory-system evidence — waves 504-1068 (2026-12-24)

518. in-band ECC performance impact (B+ peer-reviewed): ECC on GDDR costs bandwidth structurally through separate redundancy transfers — datacenter-vs-consumer bandwidth comparisons are ECC-state-confounded, and decode being bandwidth-bound makes ECC state a real cross-hardware variable
684. memory bus throttling hidden response (A controlled): hot machines lose memory bandwidth invisibly — memory-bound decode hit hardest with no software-visible event
724. DRAM errors in the wild (A fleet 2.5yr): correctable errors affect substantial DIMM fractions with 10x platform variance — memory reliability hardware-variable not binary
742. DRAM saturated in plateau (A- instrumented): 80-100% DRAM bandwidth vs under 30% tensor cores at plateau — direct evidence bandwidth binds decode
771. mmap IO syscall-invisible (A- kernel tracing): page-fault-driven loading with 500MB-3GB working sets — DRAM residency not I/O interface is the bottleneck
921. unified memory bandwidth measured (A cross-generation): 59-103 GB/s, 15x below A100 — bandwidth IS the system constraint
976. bandwidth fraction falls as peak rises (A cross-GPU): faster HBM smaller fractions — bandwidth upgrades diminishing for single-stream
988. row hit rates pattern-dependent (A- controlled): sequential 90% versus stride 51% — scattered access halves effective bandwidth
1035. writes saturate sooner (A cross-platform): consistent across all platforms and memory types — write-heavy hits the wall earlier

## Kernel memory-management evidence — waves 504-1068 (2026-12-24)

510. production OOM incidents validating the memory-only policy (B+ post-mortems): FlashInfer JIT ate 44 GiB in 61 seconds; MemoryMax never applied because CUDA allocations are not cgroup-charged and earlyoom never fired because its ANDed swap threshold stayed satisfied — the exact failures the project's design addresses
527. TensorRT-LLM THP compaction stall (A- vendor production incident + fix): madvise-hugepage pools on fragmented hosts enter synchronous direct compaction per fault — population collapses from GB/s to GB/min and the host-wide NVIDIA driver lock stalls all CUDA startups; at 300GB/rank the server could not start at all. Long-running fragmentation + madvise + sync defrag is a measured production trap
556. earlyoom wrong-process kills (B documented defect): oom_score_adj weighting doesn't track actual consumption — important system processes die instead of the memory hog; userspace OOM killers have victim-selection failure modes distinct from the kernel's
574. swappiness kernel documentation (A kernel docs): a RELATIVE IO COST knob (0-200), not a swap-eagerness dial — values beyond 100 correct for zram/zswap; the folklore always-1/10 is mechanism-blind, validating read-only advisory
575. swappiness kubernetes stress tests (A- controlled production-grade): swap behaviour is a multi-parameter interaction; cgroup-scoped memory.swap.max=0 beats global swappiness for protecting critical services
588. HugeTLB vmemmap reclamation (B+ measured practitioner): HVO frees struct-page metadata — 1.75 GiB on 128 GiB systems, enough to turn OOM into working; THP does NOT help because it remaps without freeing metadata
593. Redis TLB collapse with THP (A- perf-counter measurements): data-load TLB misses fall 71M to 315K (225x); but THP often matches static hugepages and some TLB-sensitive memory cannot be hugepage-mapped — allocation-path-dependent
597. page reclamation assessed (A- peer-reviewed 7-app study): MGLRU makes better decisions at higher cost, but benefits diminish under severe memory constraint — exactly the inference regime; reclaim gains are pressure-dependent
606. THP fragmentation degradation (A- peer-reviewed controlled): Redis degrades 19% at 80% fragmentation, utilization collapses to 11%; khugepaged/kcompactd background activity is itself a benchmark noise source
607. MongoDB THP advice reversal (B+ vendor version-conditional): disable through 7.0, reversed in 8.0 after TCMalloc upgrade — THP folklore encodes allocator behaviour; evidence can invert across versions
608. THP empirical ambiguity formal analysis (B survey): theoretical benefit established for contiguous workloads but empirical record ambiguous — validates madvise-tiering over system-wide always
624. parallelised KSM measurements (A- USENIX ATC controlled): KSM savings take minutes to converge — scan cost immediate while savings lag; corroborates the KSM caution diagnostic
653. kernel OOM ineffectiveness (B+ Facebook production): hosts churn pages unboundedly before kernel kill — 30-minute lockups eliminated by userspace oomd acting early; corroborates the watchdog design
655. low-memory thrashing analysis (B+ maintainer): reclaiming pages the workload needs is thrashing regardless of policy — the only fixes are killing or adding memory
656. distro OOM-manager absence (C+ reproduced test): stock distributions ship no userspace OOM manager — trivial memory exhaustion freezes systems a minute-plus; default systems unprotected
689. KSM CPU profile (B+ peer-reviewed): comparison 28.77% and checksum 26.14% of scan cycles — dedup is inherently CPU-expensive scaling with memory size regardless of duplicates found
690. KSM copy-on-write costs (B+ empirical): every write to a shared page triggers a measurable COW break — the CPU tax recurs for write-heavy workloads
691. KSM convergence tradeoff (B+ peer-reviewed): dedup systems suffer either slow convergence or high CPU — no configuration where dedup is cheap
692. KSM timing side channel (B+ security peer-reviewed): cross-VM page-existence detection via write timing — dedup is a confidentiality trade-off on multi-tenant hosts
697. Redis vendor THP mechanism (A vendor docs): fork persistence plus hugepages triggers copy-on-write of nearly whole process memory — vendor says never; cross-validates project tiering
698. MongoDB THP reversal (A vendor docs): disable through 7.0, REVERSED in 8.0 after TCMalloc upgrade — tuning recommendations expire with software versions
699. Oracle THP availability harm (A vendor docs): memory-access delays severe enough to restart cluster nodes — static HugePages avoid the dynamic stall path
706. memory limit invisible harm (B+ controlled): reclaim consumes execution time invisible in raw usage; removing tenant limits caused 5.7x cache-thrash slowdown — boundaries necessary but costly
707. swapless containment failure (B+ kernel report): memory.high can fail completely without swap causing OOM outside the cgroup without warning
719. dirty_ratio outdated (B practitioner): percentage tuning meaningless on large-memory machines — bytes interface exists because ratio broke down
730. MGLRU nondeterministic (A- peer-reviewed): high performance variation across identical runs — inherently confounds benchmarking; validates read-only posture
731. zswap kernel evolution (B+ kernel measurements): large-folio swap-out active development with hardware offload — tuning guidance ages quickly
785. khugepaged blocks the region it promotes (A peer-reviewed): faults stall across the entire 2MB range during preparation — asynchronous hugepage formation not transparent
786. LIU migration compaction waste (A ASPLOS): unmovable-page blocks migrate 511 pages uselessly adding 2.5ms per allocation often failing anyway — overhead reduction 62-99% possible
794. exascale noise recipe (A production SC25): dedicated system CPUs, interrupts offloaded, RCU offloaded, THP off, compaction off — validated composite
817. swap cold versus warm (A- controlled): 235B 41s cold versus 11s warm — file-cache residency halves-to-quarters swap cost; loading always the expensive direction
849. hugepage fragmentation doubles (A production-trace): 2.15x versus 1.03x for 4KB and worsens over time — long-lived objects pin hugepages
851. average fragmentation misleads (B+ analysis): rapid fluctuations not waste — time scale determines whether freeing is churn or saving
906. faults worse on fragmented systems (A instrumented): significantly worse for ALL workloads — fresh-boot benchmarks misrepresent production
908. THP fault amplification (A- analysis): many small cheap faults become fewer large expensive ones — redistribution not elimination
930. hotness fragmentation limits reclaim (A- analysis): shared pages unreclaimable — placement property invisible to statistics
946. KV block size tradeoff (A- design analysis): reuse versus fragmentation — no universally correct answer
947. OS paging transfers to KV (A peer-reviewed): non-contiguous storage eliminates external fragmentation at indirection cost
1003. bookkeeping lifecycle leak class (B+ production): unbounded growth masquerading as fragmentation — recurring production pattern
1037. KSM scanning significant (A- controlled): continuous CPU consumption scaling with memory and aggressiveness — dedup not free
1038. CoW thrashing nullifies dedup (B+ analysis): merge-then-unmerge pure overhead — value depends on page stability inference lacks
1039. no universal KSM config (A- empirical): workload-dependent — corroborates read-only stance with mechanism evidence
1057. THP vicious cycle (A OSDI): promotion consumes contiguity then compaction thrashes — aggressive THP self-destructs what it depends on
1058. hugepage allocation fails (A- stress): 0% success fragmented, re-accumulates after compaction — continuous degradation not one-time state
1059. kernel placement controls fragmentation (B+ analysis): tainted count necessary not sufficient — scattered unmovables block hugepages regardless

## OS and scheduling evidence — waves 504-1068 (2026-12-24)

543. WSL2 inference penalty measured (B+ controlled, 30 runs per configuration): systematic WSL2 penalty vs native Windows and Linux across models and prompt complexities — CPU-only inference pays a measurable virtualisation tax in WSL2, complementing the KVM/Docker evidence with the desktop-hypervisor case
550. scheduler benchmark variance (B+ controlled multi-workload): no single scheduler wins — `none` best for random/concurrent, mq-deadline/BFQ/Kyber edge ahead on io_uring sequential; workload-dependent even on one device, validating read-only advisory over automated scheduler switching
551. Retbleed mitigation performance cost (A- controlled + production bisect): 14-39% per researcher characterisation, up to -70% compute in virtualised environments per VMware's bisect — but generation-specific (Zen1-2, Skylake-Coffee Lake affected, Zen3+ not); mitigation costs are real yet bounded to specific generations and workload types, adding nuance to the inference-specific debunking
563. OS noise characterisation and isolation tuning (A- peer-reviewed rtla osnoise): nohz_full + rcu offload + IRQ housekeeping migration measurably cuts OS noise — but measured for NFV/real-time, not inference; transfer to decode is plausible-directional, unproven, advisory-only
564. isolation jitter reduction measurements (B+ controlled): system-level isolation cuts jitter 2.4x, but OS interrupts still hit isolated cores with ~20us spikes without the full stack — partial isolation is measurably worse than complete or none; half-measures are a configuration trap, reinforcing the no-partial-presets design
752. sched_ext experimentation platform (B+ conference): BPF scheduling enables production-safe experiments — scheduler conclusions age fast
793. OS noise 50000x reducible (A controlled): 0.5484% to 0.00001% primarily through CPU isolation — noise floor real but requires deliberate architecture
795. GPU IRQs need dedicated CPUs (A- production): accelerator interrupt load is first-class interference for application cores
810. hypervisor small differences (A- peer-reviewed): KVM 98-100%, Xen/VMware 96-99% — passthrough itself not the overhead source
811. VM overhead outside accelerator (B+ controlled): training-time overhead persists with passthrough — costs live in IO/memory/CPU paths
835. NVML 100ms update floor (A- cross-device): faster sampling returns 79-93% stale values — below-floor sampling is noise not resolution
883. map-unmap exceeds DMA time (B+ measurements): translation dominates small transfers — passthrough eliminates most cost
943. virtualization isolation incomplete (A- survey): memory subsystem never fully isolated — co-located inference inherits neighbor noise
1022. noise spatially nonuniform (A- measurements): varies by core and thread — synchronisation amplifies disproportionately
1023. noise floor residual (B+ controlled): mitigation reduces but never eliminates — benchmarks always carry interference floor
1024. noise includes userspace (A- formalization): any non-application instruction time — isolation must account for all contention
1046. no consistent repeatability (A- multi-model): nondeterminism pervasive — single-run evaluation is noise sampling

## Measurement-methodology evidence — waves 504-1068 (2026-12-24)

530. deriving effective bandwidth from decode timings (B methodology): seconds-per-token = fixed cost + bytes/bandwidth fitted over a dense-model ladder recovers effective delivered bandwidth without vendor counters — a reproducible measurement-methodology candidate for bench
552. retbleed=stuff recovery measurements (B+ controlled geomean): call depth tracking recovers 15% geomean over default IBRS while retaining mitigation — 89% of unmitigated performance; the security/performance trade-off is not binary, but generation-bounded
582. Arc B580 backend depth-dependence (A- controlled same-commit): SYCL 1.9-3.5x faster decode corroborated; Vulkan prompt lead halves with context depth — backend rankings are depth-dependent, single-depth benchmarks overstate
688. kernel IO path cost (B+ measurement context): Linux stack peaks 3.4M vs SPDK 5.9M IOPS — kernel bypass worth ~40% at extreme queue depths
747. perplexity-benchmark relationship unclear (A- peer-reviewed): perplexity preservation does not certify task preservation — validate the actual workload
799. per-sample variance hidden (A- analysis): aggregate accuracy hides severe per-task degradation — validate distributions not means
800. 4-bit cliff replicated (A- replication): independent group confirms up to 16% drops regardless of method — reproducible across teams
857. warmup discipline with convergence gate (B+ methodology): three discarded runs plus CV-below-5% gate — cold-start variance outlasts fixed warmup counts
920. manufacturing performance variance (A- multi-node): identical models differ — homogeneous-cluster assumptions fail at scale
922. blit copy overhead 75x small transfers (A- benchmark): command submission dominates small copies — zero-copy benefits size-dependent
924. MPS versus naive shader 5x (B+ measurements): library maturity dominates achieved compute
1005. voltage droop inherent (A- measurements): 75-92mV even optimised — supply never truly constant during transients
1008. mitigation partial (B measurements): auxiliary circuits reduce only 25-36% — voltage variation persistent operating condition
1011. protobuf versus JSON 2-3x (B+ benchmark): serialization format measurable per-request CPU cost
1031. performance counters nondeterministic (A 11-CPU): even retired instructions vary — measurement infrastructure carries irreducible variance
1047. probability-level variance (B+ analysis): instability continuous not binary — variance even when tokens match
1061. contention measurement care (A- methodology): both units must run throughout — bandwidth share depends on both kernels' intensities
1066. package versus wall divergence (B+ methodology): system 15-25x package on Apple Silicon — measurement boundaries determine comparability
1067. phase-resolved measurement needed (B+ methodology): prefill decode different signatures — single numbers mix unlike regimes

## Reliability and storage evidence — waves 504-1068 (2026-12-24)

525. NVIDIA driver persistence vendor documentation (A vendor): GPU init costs 1-3s per GPU from ECC scrubbing; headless Linux deinitialises the GPU when the last client exits and non-persistent driver state reverts — persistence mode matters for intermittent inference servers
686. SSD preconditioning degradation (A- controlled): drives rated 1M IOPS deliver ~770K after preconditioning — spec-sheet numbers assume fresh state
725. Facebook error incidence (A entire fleet): monthly correctable incidence 1.5-2.6% of servers, uncorrectable near zero — errors are constant background varying month to month
727. error rates platform-variable (A fleet comparison): correctable rates vary 10x across platforms — cannot infer reliability from technology generation
728. correctable errors early warning (B+ synthesis): CE telemetry precedes uncorrectable failures — rising counts flag DIMMs for replacement
778. checkpoint SSD wear (B+ peer-reviewed): TB-scale periodic writes are real lifetime challenges; redundancy exploitation cuts writes 31%
779. QLC reliability comparable when mitigated (A- first field data): controller mitigation closes the gap — but trades performance and endurance visibly
819. fastsafetensors parallel loading (A- controlled): default deserialisers leave SSD bandwidth unused — the load path is software-limited first
874. coalescing heuristics disaster potential (A- analysis): device-level adaptivity fundamentally limited — corroborates NVMe coalescing advisory
892. wear leveling causes WA (A controlled): up to 5.4x of total 11.49 — the protection mechanism is itself a wear source
893. sequential allocation near-ideal WAF (A- peer-reviewed): 1.02 versus 1.4 spec — allocation pattern not volume determines wear
894. SSD aging accelerates (B+ analysis): WA rises with age — endurance consumption superlinear
895. wear leveling fundamentally hard (A- field study): workload skew makes ideal leveling impossible — genuine trade-off
956. memory errors common (A field data): when-not-if operational reality — correction rates a health signal

## AMD-platform evidence — waves 504-1068 (2026-12-24)

584. post-barrier Spectre attacks (A IEEE S&P): IBPB flawed in BOTH Intel microcode and AMD kernel application — deployed mitigations can be quietly ineffective; sysfs presence does not imply working protection
611. gfx1151 backend asymmetries (B+ published case study): ROCm/HIP vs RADV Vulkan is a first-order performance term on unified-memory AMD
612. TTM/GTT sizing for UMA inference (B practitioner): gttsize/pages_limit determine how much of a 128GB system the GPU can use — validates amdmem's mechanism; memory then unavailable to the system
737. NAVIgator RDNA3 voltage characterization (A peer-reviewed two boards per model): voltage limits per-card even within a model — validates no-automation with academic rigor
977. ROCm maturity leap (B vendor): 76-213% claims selective but the historical gap was software maturity not silicon
978. ROCm CI parity below 10% (A- independent): not competitive with H200 mostly, eval accuracy worse — gap is infrastructure and numerics

## Apple-Silicon evidence — waves 504-1068 (2026-12-24)

506. GPU utilization metric misleadingness (A- peer-reviewed convergent): nvidia-smi utilization means any-kernel-active — a single thread block can read 90%; SMACT/SMOCC measure actual SM usage; utilization-based tuning decisions built on nvidia-smi measure the wrong thing, and memory-bandwidth utilization is the decode-relevant signal
529. Apple Silicon decode bandwidth profiling (B+ peer-reviewed): ~85% of theoretical peak utilised in decode; the LM head dominates read bandwidth (up to 471 GB/s on M2 Ultra) — decode is bandwidth-shaped end to end with the head a disproportionate consumer
651. tiered memory thrashing (A- controlled emulation): working sets larger than fast tier plus uniform hotness cause promotion/demotion thrash — exactly the inference-machine pathology
923. GPU-ANE co-scheduling breaks roofline (A- calibrated): 12.39 versus 9.42 TFLOPS — heterogeneous compute untapped on Apple Silicon

## Offload and transfer evidence — waves 504-1068 (2026-12-24)

770. fadvise DONTNEED releases model pages (A- peer-reviewed): explicit release after device transfer prevents cache pollution — kernel cannot infer weight lifecycles
796. six-year interference experience (B+ operational): nohz_full, isolcpus, RCU offload durable — but a system-architecture commitment not a tweak
856. real overlap imperfect (B- caveat): roofline bounds optimistic — measured sits below theoretical max even in correct regime
1025. offload transfer-compute ratio 2400x (A peer-reviewed): 240ms transfer versus 0.1ms compute per layer — naive offloading hopeless without overlap
1027. pinned versus pageable 2.8x (A- controlled): host allocation type swings transfer cost — copy stage dominates pageable
1028. overlap recovers utilization (A- controlled): 85 to 99% — offload penalty is scheduling failure not inherent cost

## General systems evidence — waves 504-1068 (2026-12-24)

544. WSL2 Vulkan backend collapse (B reproduced): same GPU/build/model — WSL2 generated 4.6-18x slower than native Windows Vulkan with segfaults on larger models; GPU-accelerated paths degrade catastrophically through the translation layer, far worse than the CPU-only tax
566. decode microarchitectural stall decomposition (B+ systematic kernel-level): FFN-Up is memory-bound (58% memory dependency) while O-Proj/FFN-Down are execution-dependency-bound (51%, register-pressure-limited) — decode is memory-bound in aggregate but false kernel-by-kernel; kernel-quality findings corroborated at microarchitectural depth
585. Spectre/Meltdown HPC impact (B+ controlled multi-config): mitigation costs are compositional — PTI, retpoline, microcode interact; measuring one knob at a time misattributes cost
589. mlock inference rationale (B technical docs): a page fault mid-matrix-multiply costs milliseconds per token — interactive decode requires resident weights
595. dynamic cache allocation (A- EuroSys controlled): static CAT partitioning underutilises cache; dynamic reallocation gains 25% on memory-intensive SPEC and 57.6% on Redis — the right cache allocation is workload-dynamic, validating no-automation
596. LLC partitioning in clouds (A- Microsoft SoCC): cache contention is a priced resource problem; on single-tenant inference boxes the noisy neighbour is the user's own background workload
609. Strix Halo backend sweeps (B+ controlled 5-run llama-bench): 215 GB/s of 256 theoretical (84%); backend choice swings pp and tg materially — corroborates the 85-90%-of-spec bandwidth rule
616. prefetcher aggressiveness workload-dependence (B+ controlled): prefetch-friendly gain with more prefetching cores, unfriendly do best with all off — binary decision is workload-class-dependent
639. memory-bandwidth thread-scaling (B+ measured honest): one thread 119 GB/s, plateau 225 (0.827 vendor) at four threads, 14 threads DROP to 149 on E-cores — decode stops scaling after a handful; E-core inclusion can be slower
640. ggml barrier cost per token (B+ code-level analysis): 653 barriers per token on a small model; prefill amortises, decode does not — explains decode thread-scaling saturation
641. kernel-bypass demystified (A peer-reviewed iterative ablation): bypass itself neither sufficient nor necessary — syscall elimination only ~5% of the 3.81x gap; feature specialization (shed security) 49%, data locality 35%. Speed sacrifices generality/security/sharing
643. ChainIO eBPF chaining (A- peer-reviewed): each disk-read-plus-network-send incurs separate crossings and redundant copies — POSIX-path overhead is structural
645. DDR5 parity bandwidth overhead (A- HPCA): parity accounts for 25% of channel bandwidth — a quarter of nominal DDR5 bandwidth is reliability infrastructure, invisible in spec comparisons
693. network metrics limited prediction (A- production large-scale): no single network metric universally predicts application performance — tuning advice built on one metric unreliable
708. PSI stall semantics (B+ analysis): PSI measures stall exposure not allocation — the correct memory-pressure demand signal; raw usage is not
715. adaptive moderation vendor-validated (B+ controlled): hardware-managed adaptive coalescing beats hand-tuning — validates non-automation
722. PL1/PL2/Tau mechanics (A- integrator testing): PL1 is time-averaged over Tau; Intel now ships PL1=PL2 on K chips removing the sustained/burst distinction — same chips differ by firmware defaults
732. compression verification cost (B kernel docs): integrity checking decompresses every compression internally — doubles compression work
740. cross-model saturation consistency (A- controlled cluster): four architectures spanning 4x parameters all saturate at ~500 concurrent — saturation set by bandwidth not architecture
751. system tasks dominate scheduling (B+ measured): half the scheduling load is system work not the application — the OS is a major co-runner
753. kernel four-year improvement (A- controlled same-hardware): 37% geometric-mean gain across kernel versions — kernel version is a first-order performance variable; old LTS kernels forgo large free gains
772. fadvise SEQUENTIAL doubles readahead (A- production pytorch): one-line hint doubles cold-load read sizes — first-order loading impact
774. noisy neighbor slice-wide (B+ controlled): shared-cache systems have no isolation by default
775. CAT cross-workload confirmation (B+ controlled): significant benefits across network-function scenarios — real primitive requiring manual configuration
776. way-partitioning coarse granularity (B+ analysis): cache allocated in 5% associativity units — fine-grained allocation impossible on commodity hardware
782. FA2 only 35% H100 utilisation (A peer-reviewed): FA3 reaches 85% with generation-specific async — software maturity lags hardware years
788. memory zeroing first-order fault cost (A- instrumented): zeroing and allocation dominate fault paths — costs policy-dependent invisibly
790. driver load detection fails inference (B+ production): card stayed P8 at 100% utilisation — bursty inference invisible to driver heuristics
838. static CAT wrong both ways (A- peer-reviewed): underutilises and starves simultaneously — dynamic management needed beyond OS tooling
839. contention model-dependent (A- multi-model): worker-scaling walls model-specific — co-location guidance must be per-workload
840. partitioning preserves not creates (B+ peer-reviewed): isolation is harm-reduction never performance-add
854. arithmetic intensity contextual (A- formal): the memory wall moves with workload — regime classification must be workload-aware
855. roofline turning point hardware-specific (B+ demonstration): 200 OPs/byte on A6000 FP16 — regime boundaries differ across hardware
858. spread is the significance floor (B consensus): a change smaller than run-to-run spread is not a result
864. correctness gates precede speed (B reference): a fast broken model looks very fast — verify outputs before measuring
870. adaptive prefetch beats fixed (A- peer-reviewed): predictability layer-dependent — static policies lose
875. IRQ affinity evidence mixed (B inconsistent): benefits workload-and-topology-dependent not universal
885. undocumented memory throttling (A- vendor-confirmed): A5000 throttles 5% below max even when configured otherwise — hidden paths exist
902. system prompts dominate hits (A production at scale): identical hardcoded prompts — hit rates are workload-property
915. CUDA graphs hurt 25% (A 116-graph): performance feature with negative cases — must measure not assume
928. workload drift orders of magnitude (A- large-scale): worst for small dense models — static tuning decays as usage drifts
931. PSI measures lost work (A production): stall-based framework validated at datacenter scale — pressure as lost-work percentage
939. vGPU 1ms timeslice (A- controlled): interference kernel-duration-dependent — aware scheduling cuts overhead 24%
941. fine-grained sharing works (A- controlled): thread-block scheduling isolates — coarse time-slicing cannot
942. GPU underutilization real (B+ production): sharing incentive genuine — isolation determines the price
944. noisy neighbors catastrophic (B+ analysis): few hungry applications saturate for everyone — impact not proportional
949. nice dilutes not isolates (A- controlled): proportional shares fluctuate with background demand — priorities unpredictable
952. application membership invisible to kernel (B+ analysis): generic scheduling cannot know which threads serve which request
962. startup bottleneck flips (A- production): compile dominates under 100GiB, weights above — target the right bottleneck per size
963. compile caching pure win (B+ production): identical output recompiles every time by default — waste elimination
964. cold start 277 to 41s (B case study): pre-warmed caches — mitigation operational not architectural
970. interference linear in TPOT (A R²0.99): 0.2ms per unit — degradation predictable from admixture
989. address mapping swings 19% (A- comparison): memory-controller mapping a hidden performance variable
994. elephant requests self-penalising (A- systematic): occupy GPUs past normal traffic yet barely affect neighbours — cost concentrates on the elephant
1002. wrapper dominates leak rate (A- comparison): Triton-wrapped 87x standalone — packaging a stability variable
1004. transients 250A at 1250A/us (A peer-reviewed): infrastructure dimensioned for averages undersized for transients
1007. transient theoretical limits (B+ analysis): droop minimizable not eliminable — fundamental constraint
1009. localhost RPC overhead (A- repeated): gRPC 6.5x transport cost — framework floor tens of microseconds per call
1032. steady-state divergence widening (A- analysis): peak-sustainable gap grows per generation — short-run extrapolation structurally wrong
1053. production reuse skewed (A production): single-turn equals multi-turn — synthetic studies miss the pattern
