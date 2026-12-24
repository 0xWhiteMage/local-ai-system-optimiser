# Wave: entry 1323 (2026-12-24)

## 1323. powersave governor consumes more energy not less: 30 percent lower power but proportionally longer execution cancels the saving — edge dnn measurement — https://doi.org/10.1145/3634769.3634809
- Grade: A (peer-reviewed controlled measurement)
- Bucket: power-management. Race-to-idle confirmed with precision: the powersave governor consumes slightly MORE energy (<0.01% but directionally consistent) than dynamic governors because 30% average power reduction is fully offset by extended execution time. Frequency reduction does not save energy for fixed work — it merely spreads the same energy over more time. Only frequency reduction that cuts leakage-dominated idle time helps.
