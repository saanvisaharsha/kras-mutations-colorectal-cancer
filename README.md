# kras-mutations-colorectal-cancer (Exploratory study)
# Exploratory Bioinformatics Analysis of KRAS Mutations in Colorectal Cancer

## Project Overview

This project explores the distribution of KRAS mutations in colorectal cancer using publicly available genomic and clinical data from cBioPortal.

The analysis focuses on identifying frequently occurring KRAS protein variants, examining the amino-acid positions affected by mutations and exploring the association between KRAS alteration status and overall survival.

This project uses secondary data analysis and does not involve machine-learning model development or original laboratory experiments.

## Dataset

- **Source:** cBioPortal for Cancer Genomics
- **Study:** Metastatic Colorectal Cancer (MSK, Cancer Cell 2018)
- **Study ID:** `crc_msk_2017`
- **Original publication:** Yaeger et al. (2018)

[View the dataset on cBioPortal](https://www.cbioportal.org/study?id=crc_msk_2017)

## Objectives

1. Examine the distribution of KRAS protein variants.
2. Identify the most frequently observed mutations.
3. Analyse the distribution of mutations across amino-acid positions.
4. Explore the relationship between KRAS alteration status and overall survival.
5. Understand how public genomic datasets can be used for exploratory cancer research.

## Methodology

The project involved the following steps:

1. Selection of the colorectal cancer study from cBioPortal.
2. Examination of the available KRAS mutation records.
3. Analysis of protein variant frequencies.
4. Grouping of mutations according to affected amino-acid positions.
5. Examination of available clinical characteristics.
6. Comparison of overall survival between KRAS-altered and unaltered groups using Kaplan–Meier analysis.

## Key Findings

- Analysed **504 KRAS mutation records**.
- Identified **31 distinct protein changes**.
- G12D, G12V and G13D were the three most frequently observed variants.
- Amino-acid positions 12 and 13 accounted for approximately **82.94%** of mutation records.
- Median overall survival was 59.93 months in the KRAS-altered group and 78.73 months in the unaltered group.
- The observed survival difference was statistically significant (log-rank p = 0.0116).

These findings describe the selected dataset and should not be interpreted as evidence of a causal relationship between KRAS mutations and survival.

## Tools and Platforms

- cBioPortal
- Apple Numbers
- Kaplan–Meier survival analysis
- Microsoft-compatible spreadsheet analysis

## Project Type

Exploratory bioinformatics project based on secondary analysis of publicly available genomic and clinical data.

## Limitations

- The analysis relies on an existing cancer dataset.
- Mutation records are not equivalent to unique patients.
- Clinical information was not available for every patient.
- Survival associations are observational and do not establish causation.
- No machine-learning model or predictive system was developed.

## References

1. Yaeger R, et al. Clinical sequencing defines the genomic landscape of metastatic colorectal cancer. *Cancer Cell*. 2018;33(1):125–136.e3. doi:10.1016/j.ccell.2017.12.004.
2. Cerami E, et al. The cBio cancer genomics portal: an open platform for exploring multidimensional cancer genomics data. *Cancer Discovery*. 2012;2(5):401–404.
3. Gao J, et al. Integrative analysis of complex cancer genomics and clinical profiles using the cBioPortal. *Science Signaling*. 2013;6(269):pl1.

---

*This project was undertaken as an independent learning exercise to explore the application of bioinformatics in cancer genomics.*
