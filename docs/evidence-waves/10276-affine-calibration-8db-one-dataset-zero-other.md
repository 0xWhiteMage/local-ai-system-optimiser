# Wave: entry 10276 (2026-12-26)

## 10276. Controlled calibration measurement for RGB-to-infrared translation: a simple affine correction fitted on validation pairs raises PSNR from 12.28 to 20.52 dB on KAIST — yet changes PSNR by less than 0.02 dB on FLIR. The same intervention is transformative on one dataset and worthless on another because the correction targets systematic intensity misalignment that only one dataset exhibits. Calibration value is dataset-conditional, not method-conditional: evaluation on a single dataset cannot distinguish a correction that fixes a real defect from one that fits a dataset-specific offset. Nearly-free corrections deserve their own measurement discipline — the cost is trivial, but so is the evidence if measured where the defect doesn't exist. Matches the hardware-generation dependence (10071) and coverage-selection artifacts: intervention effects measured in one regime routinely fail to transfer, and the honest report is the decomposition across regimes. Deployment pipelines should test corrections against multiple independent data sources before adopting them. https://arxiv.org/abs/2612.41124

- Grade: A
- Bucket: measurement-validity
