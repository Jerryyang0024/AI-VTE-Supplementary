# Supplementary material

**Dual-Track Prediction of Next-Assessment High-Risk Caprini Scores for VTE Reassessment: A Temporal Evaluation**

Jie Yang, Zhe Liu, Yang Yuan, Xin Fan, Jingjing Yang, Weiding Tang, Liqun Zhu, and He Han

**Version v1.0** · Initial submission to the *IEEE Journal of Biomedical and Health Informatics*

[View the supplementary material (PDF, 20 pages)](./Supplementary_Material.pdf) · [Download v1.0](https://raw.githubusercontent.com/Jerryyang0024/AI-VTE-Supplementary/v1.0/Supplementary_Material.pdf)

The study evaluates whether the next recorded Caprini score reaches the high-risk threshold. The primary analysis follows inpatients whose current score is below 5. The secondary analysis includes all current scores. Both analyses use the next assessment within the same hospitalization, more than 6 hours and up to 48 hours later.

## Guide to the PDF

The figure and table numbers match the references in the manuscript. Page numbers refer to the supplementary PDF.

| Section | Content | Pages |
| --- | --- | ---: |
| I. Supplementary Methods | Assessment pairing, predictor availability, preprocessing, patient grouping, model selection, calibration, and observation weighting | 1–2 |
| II. Supplementary Results | Model comparisons, operating points, interpretability, and robustness | 2–3 |
| III. Supplementary Figures | Figures S1–S14 | 4–17 |
| IV. Supplementary Tables | Tables S1–S9 | 18–20 |
| V. Reporting and Interpretation Notes | Outcome definition, study limitations, and scope of the clinical prototype | 20 |

## Figures

| Figure | Description | Page |
| --- | --- | ---: |
| S1 | L1-penalized logistic regression benchmark for the incident analysis | 4 |
| S2 | Comparison of all 20 models in the incident analysis | 5 |
| S3 | Comparison of all 20 models in the full population | 6 |
| S4 | Performance at the two prespecified operating points | 7 |
| S5 | Temporal calibration of the incident models | 8 |
| S6 | CatBoost feature importance and age dependence using TreeSHAP | 9 |
| S7 | Local TreeSHAP explanations for four representative assessments | 10 |
| S8 | FT-Transformer integrated gradients, stability across seeds, and attention | 11–12 |
| S9 | Performance by subgroup | 13 |
| S10 | Performance after removing selected predictors | 14 |
| S11 | Sensitivity analysis in returning patients | 14 |
| S12 | Changes in missingness and the frequency of previously unseen categories | 15 |
| S13 | Decision curves across the full range of threshold probabilities | 16 |
| S14 | Annotated Caprini assessment form used by the hospital | 17 |

## Tables

| Table | Description | Page |
| --- | --- | ---: |
| S1 | Development and temporal performance in the incident analysis | 18 |
| S2 | Development and temporal performance in the full population | 18 |
| S3 | Calibration results and fixed operating thresholds | 18 |
| S4 | CatBoost performance by subgroup | 19 |
| S5 | CatBoost performance in returning patients | 19 |
| S6 | CatBoost performance after removing selected predictors | 19 |
| S7 | Stability of deep learning models across random seeds | 19 |
| S8 | Sensitivity analyses using all eligible transitions and alternative weighting methods | 19 |
| S9 | Timing and provenance of predictor variables | 20 |

## Data and code

Figure S7 illustrates four representative assessments. The plots show feature names, SHAP contributions, and the rounded model probabilities reported in the manuscript. The public PDF omits the individual clinical input values from the plot labels.

The research team retains the clinical datasets, prediction files, and analysis code. Access to those resources is subject to institutional authorization and applicable data protection requirements.
