# UPR Gene Expression Analysis in Gastric Cancer and Peritoneal Metastasis

## Overview

This repository contains a transcriptomic analysis workflow to explore the expression of **GRP78 / HSPA5** and other key **UPR (Unfolded Protein Response)** genes in a public gastric cancer RNA-seq dataset.

The analysis is based on the GEO dataset **GSE314812** and focuses on comparing gene expression across different tissue groups, including:

- Normal adjacent tissue
- Primary gastric tumors
- Peritoneal metastases
- Omentum metastases
- Lymph node metastases

The goal is to provide an **exploratory transcriptomic view** of UPR-related genes in gastric cancer progression and metastatic dissemination.

---

## Dataset

- **GEO accession:** GSE314812 : https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE314812
- **Title:** *Divergent clonal evolution and tumor microenvironment remodeling shape gastric cancer peritoneal metastasis*
- **Organism:** *Homo sapiens*
- **Experiment type:** Expression profiling by high throughput sequencing
- **File used:** `GSE314812_rsem.merged.gene_counts.tsv.gz`

This file contains **gene-level raw counts**, which are used here for exploratory visualization after log-transformation.

---

## Genes analyzed

The script focuses on a core panel of UPR / ER stress genes:

- **HSPA5** — GRP78 / BiP
- **XBP1**
- **ATF4**
- **DDIT3** — CHOP
- **EIF2AK3** — PERK
- **ERN1** — IRE1
- **ATF6**

---

## Workflow

The script performs the following steps:

1. Load the RNA-seq count matrix
2. Extract the selected UPR genes using Ensembl gene IDs
3. Parse sample names to recover:
   - patient ID
   - tissue type
4. Recode tissue groups into readable labels
5. Apply **log2(count + 1)** transformation
6. Generate:
   - one **barplot per gene**
   - one **heatmap** summarizing UPR expression across tissue groups
7. Export processed tables as CSV files

---

## Outputs

The script generates:

### Figures
- Barplots of each UPR gene across tissue groups
- Heatmap of mean UPR gene expression across tissue groups

### Exported tables
- `GSE314812_upr_log2_counts_by_sample.csv`
- `GSE314812_upr_mean_by_tissue.csv`
- `GSE314812_upr_zscore_by_tissue.csv`

---

## Important note on interpretation

This analysis is **exploratory**.

Because the input file contains **raw gene counts**, the script uses **log2(count + 1)** transformation for descriptive visualization only.

This workflow is appropriate for:
- transcriptomic exploration
- pattern visualization
- hypothesis generation

It is **not** a formal differential expression pipeline.

For downstream statistical analysis, count-based normalization methods such as **DESeq2**, **edgeR**, or equivalent approaches should be used.

---

## Requirements

Python packages used:

- pandas
- numpy
- matplotlib
- seaborn

You can install them with:

```bash
pip install pandas numpy matplotlib seaborn
