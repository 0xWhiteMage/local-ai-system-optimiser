# Wave: entry 9691 (2026-12-26)

## 9691. Controlled replay of 50 identical captures across workstation, Jetson Orin Nano, and Raspberry Pi 4 with cluster-bootstrap statistics: measurement accuracy is fixed by the algorithmic backend and reproduces across platforms to within 0.01 cm, while its cost is fixed by the platform and varies 214x — accuracy and cost are SEPARABLE choices, not a tradeoff, when the backend is preserved. Additionally whole-graph INT8 quantization of the detection head fails structurally, returning zero detections because one output tensor carries both pixel coordinates and confidences — a failure no calibration strategy can avoid; excluding the head restores function. Some quantization failures are architectural certainties, not calibration problems. https://arxiv.org/abs/2611.09490

- Grade: A
- Bucket: quantization-compression
