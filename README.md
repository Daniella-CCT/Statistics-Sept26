STATISTICAL TECHNIQUES FOR DATA ANALYSIS - CA2
Heart failure: which clinical factors are linked to death during follow-up?
===========================================================================

Student:     Daniella Silveira e Silva (2026613)
College:     CCT College Dublin
Programme:   Higher Diploma in Data Analytics in Business (Sept 26 FT - Stage 1, Semester 1)
Module:      Statistical Techniques for Data Analysis
Lecturer:    Taufique Ahmed
Assessment:  CA2 - Individual assignment (60%)
Deadline:    13/12/2026
Video:       ADD LINK HERE


1. Project overview
-------------------
This project applies descriptive and inferential statistics to the medical
records of 299 patients with heart failure. The goal is to find which simple
clinical measurements are linked to death during the follow-up period, so that
a health service can decide which patients need closer monitoring and plan its
resources.


2. Dataset
----------
Name:          Heart Failure Clinical Records
Source:        UCI Machine Learning Repository (also indexed by Google Dataset Search)
DOI:           https://doi.org/10.24432/C5Z89R
Licence:       Creative Commons Attribution 4.0 (CC BY 4.0)
File:          heart_failure_clinical_records_dataset.csv
Size:          299 rows (one per patient) and 13 columns
Original data: patients admitted to the Institute of Cardiology and Allied
               Hospital in Faisalabad (Pakistan) between April and December
               2015 (Ahmad et al., 2017).

Variables used in the analysis:
- Numerical:   age (years), ejection_fraction (%), serum_creatinine (mg/dL),
               serum_sodium (mEq/L)
- Categorical: DEATH_EVENT (1 = died during follow-up), sex (1 = man),
               smoking (1 = smoker), age_group (40-59, 60-74, 75+; created in
               the notebook from age)


3. Repository files
-------------------
- CA2_Statistics_Heart_Failure_Daniella_Silveira_2026613.ipynb
  Jupyter Notebook with the full analysis: code, outputs and explanations.
- heart_failure_clinical_records_dataset.csv
  Dataset used in the notebook.
- README.txt
  This file.


4. How to run the notebook
--------------------------
1. Install Anaconda. It includes Python, Jupyter Notebook, pandas, NumPy,
   Matplotlib, seaborn and SciPy.
2. Optional - create and activate a virtual environment, as shown in class:
      conda create -n stats_ca2 python=3.11 pandas numpy matplotlib seaborn scipy notebook
      conda activate stats_ca2
      jupyter notebook
3. Save the CSV file in the same folder as the notebook.
4. Open the notebook and select Kernel > Restart & Run All.

Requirements: Python 3.9 or later, with pandas, NumPy, Matplotlib,
seaborn (version 0.11 or later) and SciPy.

The Central Limit Theorem simulation uses np.random.seed(42), so the results
are the same every time the notebook runs.


5. Notebook structure
---------------------
1. Introduction: context, dataset, variables and research questions
2. Descriptive statistics and visualisations (Task 1)
3. Confidence intervals at 90%, 95% and 99% (Task 2)
4. Hypothesis testing: six inferential tests (Task 3)
5. Deeper analysis: effect sizes, data quality, sensitivity checks,
   discussion and limitations (Task 4)
6. Conclusion
7. References (Harvard style)


6. Statistical tests (significance level = 0.05)
------------------------------------------------
RQ1  Is the mean ejection fraction different from 40%?
     One-sample t-test (parametric) -> H0 rejected (p = 0.0054)

RQ2  Is the mean age different between patients who died and who survived?
     Welch's t-test (parametric) -> H0 rejected (p < 0.001)

RQ3  Is serum creatinine different between these two groups?
     Mann-Whitney U test (non-parametric) -> H0 rejected (p < 0.001)

RQ4  Is the typical serum sodium different from 135 mEq/L?
     Wilcoxon signed-rank test (non-parametric) -> H0 rejected (p < 0.001)

RQ5  Is smoking associated with death during follow-up?
     Chi-square test of independence (non-parametric) -> H0 not rejected (p = 0.93)

RQ6  Is the mean ejection fraction different across the three age groups?
     One-way ANOVA (parametric) -> H0 not rejected (p = 0.47)

Assumptions were checked with the Shapiro-Wilk test, histograms, Q-Q plots,
expected counts and variance ratios. The notebook also includes a Central
Limit Theorem simulation, effect sizes, a Bonferroni check, a sign test and
sensitivity analyses.


7. Main findings
----------------
- The mean ejection fraction (38.08%) is slightly below the 40% cut-off for
  reduced ejection fraction (statistically significant, but a very small effect).
- Patients who died were 6.5 years older on average (65.2 vs 58.8 years;
  medium effect).
- Patients who died had higher serum creatinine (median 1.30 vs 1.00 mg/dL).
  This result did not change after removing values that look imputed.
- The typical serum sodium is above 135 mEq/L, but 27.8% of patients are
  below this limit.
- Smoking is not associated with death during follow-up
  (death rate 31.2% for smokers vs 32.5% for non-smokers).
- Ejection fraction does not differ across age groups, but the death rate
  rises from 24.0% (40-59 years) to 61.0% (75+ years).


8. Limitations
--------------
- Signs of imputed values (repeated mean values in platelets, ejection
  fraction and serum creatinine).
- Data from two hospitals in one city in Pakistan, collected in 2015, so the
  results may not apply to other populations.
- Observational data: the tests show associations, not causes.
- Different follow-up times (4 to 285 days). Survival analysis would handle
  this better, but it is outside the scope of this module.


9. Libraries
------------
pandas, NumPy, Matplotlib, seaborn and SciPy (scipy.stats). The tests use the
functions shown in class (shapiro, ttest_1samp, ttest_ind, mannwhitneyu,
wilcoxon, norm, t and binom), plus chi2_contingency and f_oneway from the same
scipy.stats library.


10. Main references
-------------------
Ahmad, T. et al. (2017) 'Survival analysis of heart failure patients: a case
study', PLoS ONE, 12(7), e0181001. doi: 10.1371/journal.pone.0181001.

Chicco, D. and Jurman, G. (2020) 'Machine learning can predict survival of
patients with heart failure from serum creatinine and ejection fraction
alone', BMC Medical Informatics and Decision Making, 20, 16.
doi: 10.1186/s12911-020-1023-5.

UCI Machine Learning Repository (2020) Heart failure clinical records
[Dataset]. Available at: https://doi.org/10.24432/C5Z89R
(Accessed: 3 December 2026).

The full reference list (Harvard style) is in Section 7 of the notebook.


11. Use of AI
-------------
Generative AI (Claude, Anthropic) was used in the development of this project,
as described in the AI declaration submitted with the assessment.
