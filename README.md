# CISC7204 Assignment 02: Diabetes Risk Indicators in Two U.S. Health Surveys

This repository presents the revised group project proposal and initial
descriptive results for **Diabetes Risk Indicators in Two United States Health
Surveys**.

**Students:** CHEN JINGYUAN, HE JIAXIN  
**Project status:** Revised proposal with initial descriptive results; final
analysis is ongoing  
**Previous proposal:** [Assignment 01 preliminary proposal](https://github.com/jingyuanchen11-coder/cisc7204-assignment-01-showcase)

## Research questions

1. In the Nutrition Health Survey, how do BMI and fasting blood glucose differ
   across recorded diabetes-status groups?
2. In BRFSS 2015, are BMI, physical activity, smoking, and related lifestyle
   variables associated with diabetes-status categories?
3. Are broad patterns consistent across the two datasets when each source is
   analyzed using its own definitions and sample design?

## What this work demonstrates

- Reviewing and revising an individual proposal into a two-member project plan
- Auditing variable definitions and diabetes-status coding before analysis
- Keeping two survey datasets separate instead of incorrectly joining
  respondent records
- Reporting group sizes, medians, and interquartile ranges for skewed data
- Planning transparent model validation and class-sensitive evaluation
- Communicating evidence without making causal or clinical-diagnosis claims

## Initial descriptive finding

The primary descriptive table uses 1,917 complete records from the processed
Nutrition Health Survey training file:

| Status group | n | BMI median (IQR) | Glucose median (IQR) |
|---|---:|---:|---:|
| No diabetes | 1,850 | 26.7 (22.7-31.2) | 97.0 (91.0-103.0) |
| Borderline or prediabetes | 48 | 29.9 (26.0-33.3) | 112.0 (101.0-121.0) |
| Diabetes | 19 | 29.1 (27.0-32.0) | 114.0 (102.0-156.5) |

The diabetes and borderline groups have higher median BMI and fasting glucose
than the no-diabetes group in this processed sample. The glucose difference is
more pronounced than the BMI difference. These are unweighted, observational
results with small positive groups, overlapping distributions, and no claim of
causality.

![BMI and fasting glucose by diabetes status](figure.png)

## Public data sources referenced

- [Nutrition Health Survey](https://www.kaggle.com/datasets/tmohamedyaser/nutrition-health-survey/data)
- [Diabetes Health Indicators Dataset (BRFSS 2015)](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)
- [NHANES diabetes questionnaire documentation](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2015/DataFiles/DIQ_I.htm)
- [NHANES plasma fasting glucose documentation](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2015/DataFiles/GLU_I.htm)

The original source data files are not redistributed in this public showcase.
Dataset versions and licence terms should be verified on the source pages.

## Scope and limitations

This repository contains a proposal and initial descriptive results, not the
final executed notebook or a clinical model. Both sources are observational;
sampling frames and variable definitions differ. Age, medication, family
history, diet, access to care, missingness, and class imbalance may affect the
results. Findings cannot establish causation or support individual diagnosis.

## Included files

- `CISC7204-Assignment02-RevisedProjectProposal.docx`: public copy of the
  revised proposal with student IDs redacted
- `figure.png`: initial descriptive BMI and glucose figure
- `README.md`: public summary, initial results, scope, and limitations

The public DOCX, footer, and filename have both student IDs redacted. The
private submission copy retains the original identification.

## Portfolio

[Data Science Portfolio](https://jingyuanchen11-coder.github.io/data-science-portfolio/)
