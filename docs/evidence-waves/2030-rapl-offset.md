# Wave: entry 2030 (2026-12-25)

## 2030. rapl energy measurements carry a constant power offset: accurate under heavy load, poor at idle and with integrated gpu — server parts measure through voltage regulators and are more accurate — validation study — https://dl.acm.org/doi/10.1145/2989081.2989088
- Grade: A (hardware-instrumented validation)
- Bucket: measurement. Power-measurement methodology evidence: rapl is a model not a meter on most client hardware — trends correlate (0.99) but absolute values carry offsets, worst exactly at idle where efficiency claims are often made. Energy measurements in the ledger built on rapl need the offset caveat; wall-power measurement remains the gold standard. Consistent with the nvml-error and apple-package-versus-wall evidence: every convenient power sensor has a systematic error structure.
