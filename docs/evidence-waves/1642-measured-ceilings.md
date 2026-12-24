# Wave: entry 1642 (2026-12-24)

## 1642. sustained hardware ceilings diverge from vendor specifications: measured 239.7 versus claimed bandwidth on jetson thor, and ridge points differ 3.5x across gpu classes — sc26 characterization — https://sc26.supercomputing.org/proceedings/posters/poster_files/rpost249s2-file3.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. Roofline math must use MEASURED ceilings: sustained compute and bandwidth differ meaningfully from vendor peaks across edge and datacenter GPUs, producing ridge points of 163-575 FLOP/byte depending on class. Whether decode is compute or memory bound is hardware-class-dependent — the same model crosses the ridge on different hardware. Operating-point arithmetic requires measured, not spec-sheet, ceilings.
