# Wave: entry 2229 (2026-12-25)

## 2229. perf measurement overhead varies with workload and event count: multiplexing cost high, inherent run-to-run variation 0.5-2 percent even unmonitored — measurement methodology — https://openlab-archive-iv-v.web.cern.ch/openlab-archive-iv-v/sites/test-static-05.web.cern.ch/files/technical_documents/TheOverheadOfProfilingUsingPMUhardwareCounters.pdf
- Grade: A- (methodology measurement)
- Bucket: methodology. The measurement-tax quantified: profiling perturbs what it measures, and unmonitored runs still vary half to two percent inherently. Small performance differences (under 2 percent) are structurally unmeasurable without heavy repetition. Calibration for interpreting close benchmark comparisons everywhere: differences within a few percent are noise unless carefully isolated.
