# Cortisol and Premenstrual Disorders: Open Data and Analysis Code
This repository contains the data and analysis code accompanying the following manuscript:

> **Bencker et al.**  
> *Cortisol activity and cortisol stress response in premenstrual disorders: A systematic review and meta-analysis*

**Date:** December 7, 2026  
**Author:** Celine Bencker  
**Contact:** celine.bencker@univie.ac.at  
**License:** CC BY 4.0 (data and analysis code)

## Contents

| Path | Contents |
|---|---|
| `COR_PMS_reproducible_analysis.Rmd` | Analysis notebook containing the commented analysis code. |
| `COR_PMS_reproducible_analysis.html` | Rendered version of the notebook - for display of the code and results without runnning the code yourself. |
| `data/01_car_effect_sizes.csv` | Cortisol awakening response (CAR) analysis and review data. |
| `data/02_diurnal_decline_effect_sizes.csv` | Diurnal-decline analysis and review data. |
| `data/03_ufc_effect_sizes.csv` | Urinary free cortisol (UFC) analysis and review data. |
| `data/04_stress_reactivity_effect_sizes.csv` | Stress-reactivity analysis and review data. |
| `data/05_stress_recovery_effect_sizes.csv` | Post-stressor recovery analysis and review data. |
| `data/06_pharmacological_challenge_data.csv` | Pharmacological-challenge review data (only part of qualitative review). |
| `data/*_quality.csv` | Item-level quality assessments per cortisol domain used to calculate study-quality indices. |

## How to reproduce the analyses

1. Keep the folder structure unchanged and use this folder as the working directory.
2. Install R and the packages `tidyverse`, `metafor`, `dmetar`, `metaviz`, `knitr`, and `gridExtra`.
3. Open `COR_PMS_reproducible_analysis.Rmd` in RStudio and run code


## Analysis-dataset variable dictionary

Not every variable applies to every outcome domain. A blank cell means that the value is unavailable or not applicable.

### Main characteristics

| Variable | Meaning |
|---|---|
| `domain` | Cortisol outcome domain represented by the row. |
| `analysis_component` | Analysis-ready outcome within the domain, such as a change effect or a single-time-point level. |
| `data_type` | Role of the row, for example an effect-size input, reported contrast, or systematic-review-only record. |
| `study_id` | Stable study identifier. |
| `effect_id` | Unique row/effect identifier used as the nested effect level in multilevel models. |
| `author` | First-author label. |
| `publication_year` | Publication year. |
| `meta_analysis_exclusion_reason` | Reason a study is not included in the meta-analysis. |
| `review_category` | Review classification attached to the study record. |
| `analysis_sample_size` | Sample size used for the represented quantitative comparison. |
| `study_n` | Total sample size represented by the broader study record. This can exceed `analysis_sample_size` when an analysis uses an eligible subset or an independent phase-specific sample. |
| `n_pmd` | Number of participants in the PMD group used for the represented comparison. |
| `n_control` | Number of control participants used for the represented comparison. |
| `mean_age_years` | Mean participant age in years for the represented sample. If age reported by group: this variable represents the calculated sample-weighted mean | 
| `pmd_subtype` | Original PMD concept wording retained from the study record; no subtype harmonization is applied. |
| `pmd_subtype_original` | Explicit provenance copy of the original PMD concept wording. |
| `pmd_assessment` | Harmonized prospective/retrospective PMD assessment classification. |
| `cycle_phase` | Harmonized menstrual-cycle phase. |
| `cycle_phase_description` | Detailed cycle-phase wording or timing description. |
| `specimen` | Biological specimen type, such as saliva, blood, or urine. |
| `psychiatric_comorbidity_handling` | Study eligibility rules concerning psychiatric comorbidity; `not reported` when the study provided no information. |
| `moderator_psychiatric_comorbidity` | Harmonized psychiatric-comorbidity category used in CAR/diurnal moderator analyses, including `not reported` as a category. |
| `comorbidity_moderator` | Harmonized psychiatric-comorbidity category used in UFC and stress-response moderator analyses, including `not reported` as a category. |
| `reported_measurement_unit` | Cortisol unit reported for the represented measurement. |
| `stress_task_original` | Original stressor or challenge description. |
| `notes` | Consolidated study-, group-, outcome-, and analysis-specific decisions and notes from the original extraction and preprocessing records. |

### CAR variables

| Variable | Meaning |
|---|---|
| `time_since_awakening_minutes` | Minutes from awakening to the post-awakening CAR measurement. |
| `original_pre_mean_Control`, `original_pre_mean_PMD` | Extracted awakening means for control and PMD groups. |
| `original_pre_sd_Control`, `original_pre_sd_PMD` | Extracted awakening standard deviations for control and PMD groups. |
| `original_pre_unit_Control`, `original_pre_unit_PMD` | Extracted units for the awakening measurements. |
| `original_post_mean_Control`, `original_post_mean_PMD` | Extracted post-awakening means for control and PMD groups. |
| `original_post_sd_Control`, `original_post_sd_PMD` | Extracted post-awakening standard deviations for control and PMD groups. |
| `original_post_unit_Control`, `original_post_unit_PMD` | Extracted units for the post-awakening measurements. |

### Diurnal-decline variables

| Variable | Meaning |
|---|---|
| `measurement_unit` | Unit attached to the extracted diurnal measurements when the general reported-unit field is blank. |
| `morning_timepoints_pmd`, `morning_timepoints_control` | Morning sampling times or time-point descriptions for PMD and control groups. |
| `evening_timepoints_pmd`, `evening_timepoints_control` | Evening sampling times or time-point descriptions for PMD and control groups. |
| `morning_mean_control`, `morning_mean_pmd` | Extracted morning means. |
| `evening_mean_control`, `evening_mean_pmd` | Extracted evening means. |
| `morning_sd_control`, `morning_sd_pmd` | Extracted morning standard deviations. |
| `evening_sd_control`, `evening_sd_pmd` | Extracted evening standard deviations. |
| `moderator_morning_evening_interval_hours` | Hours between the selected morning and evening measurements. |
| `level_mean_control`, `level_mean_pmd` | Means used in the separate morning- or evening-level analysis row. |
| `level_sd_control`, `level_sd_pmd` | Standard deviations used in the separate morning- or evening-level analysis row. |

### UFC variables

| Variable | Meaning |
|---|---|
| `group_name_pmd`, `group_name_control` | Original group labels for the PMD and control groups. |
| `original_unit` | Unit attached to the extracted UFC statistics. |
| `original_mean_pmd`, `original_mean_control` | Extracted UFC means. |
| `original_sd_pmd`, `original_sd_control` | UFC standard deviations used for effect-size calculation. |
| `original_se_pmd`, `original_se_control` | Extracted standard errors where reported; blank when not reported. |

### Stress-reactivity variables

| Variable | Meaning |
|---|---|
| `baseline_time_control_minutes`, `baseline_time_pmd_minutes` | Selected baseline time relative to stressor onset for each group. |
| `peak_time_minutes` | Selected post-stressor peak time. |
| `baseline_mean_control`, `baseline_mean_pmd` | Extracted baseline means. |
| `peak_mean_control`, `peak_mean_pmd` | Extracted peak means where directly available. |
| `baseline_sd_control`, `baseline_sd_pmd` | Extracted baseline standard deviations. |
| `peak_sd_control`, `peak_sd_pmd` | Extracted peak standard deviations. |
| `reported_change_control`, `reported_change_pmd` | Reported baseline-to-peak changes, where available. |
| `reported_change_sd_control`, `reported_change_sd_pmd` | Standard deviations of reported changes, where available. |
| `reconstructed_peak_mean_control`, `reconstructed_peak_mean_pmd` | Peak means reconstructed from stored baseline and reported-change values where a peak mean was not directly available. |
| `change_value_source` | Indicates whether the change input was directly reported or calculated from the stored measurements. |
| `moderator_symptom_phase` | Stored phase classification used for phase-specific stress-response analyses. |
| `moderator_time_to_peak_minutes` | Minutes from stressor onset to the selected peak. |
| `moderator_stress_task` | Harmonized stress-task category used in subgroup analysis. |
| `moderator_time_of_day` | Harmonized sampling-time-of-day category. |
| `moderator_time_of_day_note` | Detailed sampling-time information supporting the time-of-day category. |
| `level_mean_control`, `level_mean_pmd` | Means used in the separate baseline- or peak-level analysis row. |
| `level_sd_control`, `level_sd_pmd` | Standard deviations used in the separate baseline- or peak-level analysis row. |

### Stress-recovery variables

| Variable | Meaning |
|---|---|
| `peak_time_control_minutes`, `peak_time_pmd_minutes` | Selected peak time relative to stressor onset for each group. |
| `recovery_time_control_minutes`, `recovery_time_pmd_minutes` | Selected recovery-measurement time relative to stressor onset for each group. |
| `peak_mean_control`, `peak_mean_pmd` | Extracted selected-peak means. |
| `recovery_mean_control`, `recovery_mean_pmd` | Extracted selected-recovery means. |
| `peak_sd_control`, `peak_sd_pmd` | Extracted peak standard deviations. |
| `recovery_sd_control`, `recovery_sd_pmd` | Extracted recovery standard deviations. |
| `reported_change_control`, `reported_change_pmd` | Reported peak-to-recovery changes, where available. |
| `change_value_source` | Indicates whether the change input was directly reported or calculated from the stored measurements. |
| `moderator_symptom_phase` | Stored phase classification used for phase-specific stress-response analyses. |
| `moderator_time_to_recovery_minutes` | Time from stressor onset to the selected recovery measurement. |
| `moderator_peak_to_recovery_minutes` | Time between the selected peak and recovery measurements. |
| `moderator_stress_task` | Harmonized stress-task category used in subgroup analysis. |
| `moderator_time_of_day` | Harmonized sampling-time-of-day category. |
| `moderator_time_of_day_note` | Detailed sampling-time information supporting the time-of-day category. |
| `level_mean_control`, `level_mean_pmd` | Means used in the separate recovery-level analysis row. |
| `level_sd_control`, `level_sd_pmd` | Standard deviations used in the separate recovery-level analysis row. |

### Pharmacological-challenge variables

| Variable | Meaning |
|---|---|
| `pharmacological_protocol` | Challenge or suppression protocol. |
| `pharmacological_result_statistic` | Type of reported result statistic. |
| `reported_median_pmd`, `reported_median_control` | Reported medians for PMD and control groups. |
| `reported_q1_pmd`, `reported_q1_control` | Reported first quartiles for PMD and control groups. |
| `reported_q3_pmd`, `reported_q3_control` | Reported third quartiles for PMD and control groups. |

## Sample-size fields

`analysis_sample_size` is the number of participants contributing to the represented comparison. `study_n` is the broader study sample represented in the review record. They differ when an outcome uses an eligible subgroup, when outcome data are unavailable for part of the sample, or when independent phase-specific samples are represented by separate analysis rows.

- Rabin 1990 (`#338`): UFC uses 5 PMD and 7 control participants (`analysis_sample_size = 12`, `study_n = 14`). The pharmacological challenge uses 7 PMD and 7 control participants (`analysis_sample_size = study_n = 14`).
- Huang 2015 (`#34`): each phase-specific comparison uses 18 PMD and 18 control participants (`analysis_sample_size = 36`). The follicular and luteal groups are independent in the between-subjects design, giving `study_n = 72`; no participant was tested twice.
- Segebladh 2013 (`#46`): the diurnal analysis uses 22 PMDD and 30 control participants (`analysis_sample_size = 52`), while the broader record contains 56 participants.
- Odber 1998 (`#68`): the analysis uses the eligible PMC-D and non-PMC groups (5 and 13 participants; `analysis_sample_size = 18`) from a broader sample of 28.
- Girdler 2007 (`#79`): the analysis uses the no-abuse PMDD and control groups (13 and 30 participants; `analysis_sample_size = 43`) from a broader sample of 67. Abuse-exposed groups are excluded because abuse exposure may independently affect HPA-axis functioning.

## Quality-dataset variable dictionary

| Variable | Meaning |
|---|---|
| `domain` | Outcome domain to which the assessment applies. |
| `study_id` | Stable study identifier used to join quality scores to analysis rows. |
| `author` | First-author label. |
| `publication_year` | Publication year. |
| `quality_item` | Assessed quality criterion. |
| `quality_component` | General-study, PMD, or cortisol component. |
| `judgement_original` | Recorded item judgement. |
| `judgement_used` | Harmonized judgement used for scoring. |
| `applicable` | Whether the item applies to the study/domain. |
| `item_maximum` | Maximum attainable points for the item. |
| `excluded_from_denominator` | Points removed from the possible-score denominator when an item is not applicable. |
| `points_awarded` | Points awarded for the item. |

The notebook groups these rows by study and calculates `quality_overall`, `quality_pmd`, and `quality_cortisol`. These three indices are derived variables and therefore are not stored in the analysis CSVs.

## Variables calculated in the notebook
- Morris/Hedges effect estimates (`yi`), sampling variances (`vi`, `vi_r30`, `vi_r70`, and `vi_r90`), standard errors, and confidence intervals.
- Within-group changes, pooled standard deviations, degrees of freedom, and small-sample corrections.
- The symptomatic/non-symptomatic `moderator_symptom_phase` used in the general cycle-window analyses, derived reproducibly from `cycle_phase`; the stress-response files also retain their stored phase code for the dedicated phase-specific analyses.
- `quality_overall`, `quality_pmd`, and `quality_cortisol`, calculated from the item-level quality files.
- Model estimates, confidence intervals, prediction intervals, heterogeneity statistics, and all plot objects.
