# Wave: entry 4670 (2026-12-26)

## 4670. offline inference consumes up to 30 percent of production gpus while online prefill instances leave up to 38.3 percent of capacity idle as resource bubbles because bursty arrivals cannot fill compute-intensive phases — production measurement — https://giorgioercixu.github.io/static/papers/sosp26-acdc.pdf

- Grade: A (production measurement, SOSP, 23B requests)
- Bucket: serving. The prefill bubble quantified at production scale: disaggregated prefill idles over a third of capacity because burst gaps cannot be smoothed making hybrid scheduling the recovery mechanism — 38 percent idle. burst-driven. capacity waste.
