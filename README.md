# GSE134993 Replication: Analysis of Gene Expression in Liver Fibrosis

![R](https://img.shields.io/badge/R-4.x-276DC3?logo=r)
![DESeq2](https://img.shields.io/badge/DESeq2-1.x-green)
![edgeR](https://img.shields.io/badge/edgeR-4.x-green)
![License](https://img.shields.io/badge/License-Educational-lightgrey)

This project focuses on reproducing the analysis of the [GSE134993](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE134993) study, investigating the relationship between specific gene expression profiles and the development of liver fibrosis and cirrhosis.

---

## Table of Contents

- [Overview](#overview)
- [Methodology](#methodology)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Author](#author)

---

## Overview

The study compares gene expression in two groups of mice:
- **Control Group (WT)**: Wild-type mice
- **Test Group (KO)**: Knock-out mice that developed liver fibrosis

The analysis aims to identify differentially expressed genes (DEGs) and significantly impacted biological pathways.

---

## Methodology

The analysis pipeline includes:
- **Data Correlation & Quality Control**: Boxplots, Density plots, MA-plots, MDS, and PCA
- **Normalization & Differential Expression**: Performed using **DESeq2** and **edgeR** packages
- **Pathway Analysis**:
  - **DAVID**: Functional interpretation of gene lists
  - **Pathview**: Visualization of KEGG pathways
  - **SPIA**: Signaling Pathway Impact Analysis to determine pathway activation/inhibition

---

## Project Structure

```
differential-analysis-liver-cirrhosis/
├── JamieScheper_thema07.Rmd    # Main R Markdown analysis script
├── JamieScheper_thema07.pdf    # Generated report
├── data/                       # Raw count data for 9 samples (WT and KO)
└── data_output/
    ├── DAVID/                  # DEGs for functional analysis
    └── pathview_images/        # KEGG pathway visualizations
```

---

## Usage

To reproduce the analysis:

1. Open `JamieScheper_thema07.Rmd` in RStudio
2. Install required Bioconductor packages:
   ```r
   BiocManager::install(c("DESeq2", "edgeR", "pathview", "SPIA"))
   ```
3. Knit the document to generate the report

---

## Author

**Jamie Scheper**  
Bioinformatics Research
