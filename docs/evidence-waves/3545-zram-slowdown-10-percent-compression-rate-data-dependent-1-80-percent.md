# Wave: entry 3545 (2026-12-26)

## 3545. zram introduces approximately 10 percent write slowdown while compression ratios range from 1-2 percent savings on random data to 80 percent on repetitive data: effectiveness is data-content-dependent — measurement — https://www.politesi.polimi.it/bitstream/10589/234945/4/Botti_Luca___Article_Format_Thesis___Scuola_di_Ingegneria_Industriale_e_dell_Informazione___Politecnico_di_Milano.pdf

- Grade: C+ (controlled measurement, thesis)
- Bucket: linux-memory. The zram economics quantified simply: cpu cost is roughly constant but memory savings span 40x depending on content — the same configuration is a bargain or a waste depending on what is being compressed. Quantized model memory sits near the incompressible end. Validates the compression content-dependence finding with elementary arithmetic.
