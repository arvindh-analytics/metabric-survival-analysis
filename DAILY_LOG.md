## 16 Dec 2026 (Day 2)
- Done: handled all missing values. Median fill for LYMPH_NODES_EXAMINED_POSITIVE (0) and TUMOR_SIZE (23); "Unknown" group for GRADE, TUMOR_STAGE, THREEGENE, CELLULARITY, HISTOLOGICAL_SUBTYPE and BREAST_SURGERY
- Done: dropped 8 columns (ER_IHC, VITAL_STATUS, RFS_STATUS, RFS_MONTHS, PATIENT_ID, SAMPLE_ID, LATERALITY and a typo column); df_model has 1980 patients and 29 columns with no empty cells
- Learned: why recurrence columns leak the answer (RFS_MONTHS equals OS_MONTHS for 64% of patients); why the median and mode should be learned from training data only; crosstab and normalize
- Mistake fixed: a typo in a column name created an extra column; now I use the same name on both sides of "="
- Next: build time and event, Kaplan-Meier curves, split into train and test

## 15 Dec 2026 (Day 1)
- Done: loaded patient and sample files, merged them (2509 patients, no duplicates)
- Done: counted missing values; found 528 patients with no survival data, so made a separate survival table (1981 patients), then removed 1 patient with almost everything empty (1980 left)
- Learned: inputs (X) and the answer (y: survival time + status); why the answer columns must not be inputs
- Checked: ER_IHC vs ER_STATUS (agree about 93%) and THREEGENE vs CLAUDIN_SUBTYPE (related, not the same)
- Next: drop leakage columns, decide how to handle missing values.

