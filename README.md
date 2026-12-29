# kras-mutations-colorectal-cancer (Exploratory study)
# Exploratory Bioinformatics Analysis of KRAS Mutations in Colorectal Cancer


---

*This project was undertaken as an independent learning exercise to explore the application of bioinformatics in cancer genomics.*
# KRAS Mutations in Colorectal Cancer

### An exploratory computational analysis of KRAS mutation patterns, clinical characteristics, and survival outcomes in colorectal cancer.

## Overview

This project investigates the distribution of KRAS mutations in colorectal cancer using publicly available cancer genomics data from cBioPortal.

The analysis explores frequently observed KRAS variants, amino-acid mutation positions, clinical characteristics, database-based mutation annotations, overall survival, and the association between KRAS variant categories and microsatellite instability (MSI) status.

The project was conducted using Python and statistical analysis techniques in Google Colab.

## Objectives

- Identify the most frequently observed KRAS protein variants.
- Examine the distribution of mutations across amino-acid positions.
- Explore clinical and demographic characteristics of the study cohort.
- Examine database-based functional and oncogenic annotations.
- Investigate overall survival using Kaplan–Meier analysis.
- Explore differences in survival distributions across common KRAS variants.
- Evaluate the association between KRAS variant categories and MSI status.

## Dataset

**Source:** cBioPortal  
**Study:** Metastatic Colorectal Cancer (MSK, Cancer Cell 2018)  
**Study identifier:** `crc_msk_2017`

The mutation dataset contained 504 KRAS mutation records representing 495 unique samples and 486 unique patients.

This is a retrospective analysis of existing genomic and clinical data. No original sequencing or laboratory experiments were performed.

## Methodology

The analysis was conducted in Python using:

- Pandas and NumPy for data processing.
- Matplotlib for data visualisation.
- SciPy for statistical testing.
- Lifelines for survival analysis.

The workflow included:

1. Data loading and preprocessing.
2. Mutation frequency and amino-acid position analysis.
3. Clinical characteristic exploration.
4. OncoKB and other database annotation analysis.
5. Kaplan–Meier overall survival analysis.
6. Variant-specific survival comparisons.
7. Patient-level MSI association analysis.

## Key Findings

### 1. KRAS mutation distribution

- 504 mutation records were analysed.
- 31 distinct KRAS protein changes were identified.
- G12D, G12V, and G13D were the three most frequently observed variants.
- Together, these accounted for approximately 65.08% of mutation records.
- Amino-acid positions 12 and 13 accounted for approximately 82.94% of mutation records.

### 2. Mutation annotation

Based on OncoKB classifications in the dataset:

- Oncogenic: 478 records (94.84%).
- Likely Oncogenic: 22 records (4.37%).
- Likely Neutral: 3 records (0.60%).
- Inconclusive: 1 record (0.20%).

These are database annotations and should not be interpreted as independent experimental validation.

### 3. Survival analysis

The overall patient-level Kaplan–Meier analysis included 439 patients with available survival times.

- Observed events: 160.
- Censored observations: 279.
- Estimated median overall survival: 59.93 months.

A comparison of the seven most common single-variant patient groups found no statistically significant difference in survival distributions (log-rank p = 0.69).

### 4. KRAS variants and MSI status

A patient-level analysis included 290 patients with one recorded KRAS variant and one recorded MSI status.

A Monte Carlo chi-square test using 100,000 resamples identified a statistically significant association between KRAS variant category and MSI status:

- Chi-square statistic: 15.1989.
- Monte Carlo p-value: 0.02038.

This indicates an association in the analysed cohort, not a causal relationship.

## Repository Structure

```text
KRAS-Mutations-Colorectal-Cancer/
│
├── notebook/
│   └── KRAS_analysis.ipynb
│
├── figures/
│   ├── KRAS_top7_variants.png
│   ├── KRAS_position_distribution.png
│   └── KRAS_overall_survival.png
│
├── results/
│   └── KRAS_variant_annotation_summary.csv
│
└── README.md
```

## Limitations

- The analysis relies on an existing retrospective dataset.
- Some clinical variables contain missing observations.
- Repeated samples and mutation records require careful handling of patient-level observations.
- Survival comparisons are observational and do not establish causation.
- Smaller variant groups have limited sample sizes.
- Database annotations are dependent on the available annotation resources.
- MSI association findings should be interpreted within the limitations of the study cohort.

## Scope of the Project

This project represents an independent computational analysis of publicly available cancer genomics data. It is intended for educational and exploratory research purposes and does not establish clinical predictions or treatment recommendations.

## Tools and Technologies

Python | Google Colab | Pandas | NumPy | Matplotlib | SciPy | Lifelines | cBioPortal


