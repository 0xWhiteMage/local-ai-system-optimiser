# Wave: entry 1819 (2026-12-25)

## 1819. autonuma achieves only 57.76 percent average memory access locality in warehouse-scale measurement — barely better than the 50 percent of random placement — mao google measurement — https://arxiv.org/html/2411.01460v1
- Grade: A- (warehouse-scale measurement)
- Bucket: numa. The mechanism behind autonuma's measured harm quantified: its migration decisions achieve locality barely above coin-flip, meaning it pays migration costs for almost no locality benefit. Dynamic correction is not just unhelpful on inference — it is barely functional at warehouse scale either. Static placement remains the correct primitive; corroborates both the 86%-harm measurement and the static 2.63x win.
