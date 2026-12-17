## 17 Dec 2026 (Day 3)
- Looked at the min and max of the number columns for outliers. Nothing impossible, so I kept them all because they are real patients.
- Found 1 patient with OS_MONTHS = 0 (alive, censored) and removed them, 1980 to 1979 patients. Kept the patient with 0.1 months because that one died, and a death is real information.
- Made time (OS_MONTHS) and event (1 = died, 0 = censored). 1143 died and 836 are censored.
- Learned Kaplan-Meier: how the curve is built, what the tick marks mean, how to read the median survival, and the log-rank test.
- Overall median survival from the curve is 156.33 months (about 13 years). This is higher than the plain median of OS_MONTHS (116) because the curve counts censored patients properly.
- ER status curves: ER-negative drops faster in the first years, then the curves cross at around 170 months. Log-rank p = 0.0346.
- Did curves and log-rank tests for 15 variables. All were below 0.05, and most were below 0.0001. ER status was the weakest (0.0346), then radiotherapy (0.0065) and chemotherapy (0.0018).
- Learned that a p-value shows the groups differ, not why. Also that running 15 tests means a few results can come out small by luck, so ER and radiotherapy are not clear after correction (0.05 / 15).
- Mistake: df_model had 1980 rows but time and event had 1979, so the groups were not lining up. The fix was to use df_final in every line. From now on I check the shape line after Run All.
- Wrote the first version of the README (cleaning and Kaplan-Meier part) and uploaded the plots.
- Next: split into train and test, encode the text columns, scale the numbers, then the Cox model.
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

