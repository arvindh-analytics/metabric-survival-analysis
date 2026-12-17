# Breast cancer survival analysis (METABRIC)

This project is still going on. So far I have cleaned the data and done the Kaplan-Meier analysis. The prediction models (Cox, random survival forest and DeepSurv) are next, and I will update this page after each part.

## my objective

I want to predict how long breast cancer patients survive after diagnosis using their clinical details, and compare a few survival models to see which one works best. I'm a homeopathic doctor learning AI and ML, so I'm also trying to explain each result the way a doctor would.

## Data

I'm using the METABRIC breast cancer data from cBioPortal (study id brca_metabric). It comes as two files, one with patient details and one with tumour details. I haven't put the data files in this repo, you can download them from cBioPortal.

There were 2509 patients in the raw files and I used 1979 after cleaning. For each patient I use two things as the answer: how many months they were followed (OS_MONTHS) and whether they died (OS_STATUS). 1143 patients died and 836 were still alive at their last check. Those 836 are called censored, because we don't know what happened to them later.

## Cleaning

First I joined the two files on patient ID and checked for duplicates. There were none.

528 patients had no survival data at all, so I removed them. I also removed one patient who had almost every column empty, and one patient whose follow-up time was 0 months.

For missing values I filled the numbers (tumour size, lymph nodes) with the median, and gave the missing categories their own "Unknown" group (grade, tumour stage, THREEGENE, cellularity, histological subtype and breast surgery).

I dropped 8 columns:
* patient ID and sample ID, they're just labels
* VITAL_STATUS and the two recurrence columns (RFS_STATUS and RFS_MONTHS), because they give away the answer. RFS_MONTHS is exactly equal to OS_MONTHS for 64% of patients.
* ER_IHC, because it mostly repeats ER_STATUS
* LATERALITY (left or right breast), because I don't expect it to matter for survival
* one extra column I created by mistake with a typo in its name

I kept the outliers, since they are real patients.

## Kaplan-Meier curves

The median survival for all patients together was 156 months (about 13 years).

![Overall survival curve](images/01_overall_km.png)

I drew survival curves and ran a log-rank test for 15 variables. Almost all of them were below 0.05, and most were below 0.0001. The biggest differences were for tumor grade, tumor size, age and positive lymphn nodes

ER status was the weakest result (p = 0.0346). ER-negative patients did worse in the first years, then the two curves crossed.

![Survival by ER status](images/02_km_er_status.png)

![Survival by grade](images/03_km_grade.png)

![Survival by positive lymph nodes](images/04_km_lymph_nodes.png)

## Things I need to be careful about

A small p-value only tells me the groups are different. It doesn't tell me how big the difference is or why it is there.

I ran 15 tests, so some results can be small by luck alone. If I correct for that (0.05 divided by 15), ER status and radiotherapy are no longer clear results.

Doctors don't give treatment at random. Sicker patients are more likely to get chemotherapy, so a treated group doing worse doesn't mean the treatment is bad.

OS counts deaths from any cause, not only breast cancer, so the effect of age is partly other causes.

I calculated the medians for filling missing values on all patients before splitting into train and test. The effect should be very small, but it is a small leak.

The data is old, and treatments have changed since.

## Next

1. Split into train and test, and prepare the inputs
2. Cox proportional hazards model (the baseline)
3. Random survival forest
4. DeepSurv
5. Compare all models on the same test patients using the C-index

## Files

The notebook is 01-metabric-survival-analysis.ipynb and my daily notes are in DAILY_LOG.md.

