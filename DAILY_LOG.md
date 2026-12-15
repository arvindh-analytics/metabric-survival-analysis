## 15 Dec 2026 (Day 1)
- Done: loaded patient and sample files, merged them (2509 patients, no duplicates)
- Done: counted missing values; found 528 patients with no survival data, so made a separate survival table (1981 patients), then removed 1 patient with almost everything empty (1980 left)
- Learned: inputs (X) and the answer (y: survival time + status); why the answer columns must not be inputs
- Checked: ER_IHC vs ER_STATUS (agree about 93%) and THREEGENE vs CLAUDIN_SUBTYPE (related, not the same)
- Next: drop leakage columns, decide how to handle missing values, split train and test
