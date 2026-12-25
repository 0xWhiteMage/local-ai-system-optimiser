# Wave: entry 2173 (2026-12-25)

## 2173. amd epyc nps semantics documented: nps1 interleaves all channels at 94-114ns average latency while nps4 exposes quadrant locality — the knob trades latency uniformity for bandwidth locality — vendor-documentation analysis — https://zaguan.unizar.es/record/169849
- Grade: A- (vendor-documentation analysis)
- Bucket: numa. The nps tradeoff formalized: it is not more-numa-better or worse — it selects between uniform-average-latency and local-optimization-potential. Nps1 makes every access average; nps4 makes correct placement fast and wrong placement slow. The right answer depends on whether the software placement is correct — bios-level configuration interacting with os-level behavior. Multi-socket inference hosts face this at purchase time.
