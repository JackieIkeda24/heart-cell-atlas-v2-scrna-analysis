
# Single-Cell RNA-seq Analysis of Human Cardiomyocytes

## Overview

This project investigates gene expression profiles and identifies
candidate marker genes of mature human atrial and ventricular
cardiomyocytes using publicly available single-cell RNA sequencing
(scRNA-seq) data from the Human Heart Cell Atlas v2.

The analysis includes exploratory data analysis, quality control
assessment, dimensionality reduction, highly variable gene
identification, and differential gene expression analysis using Scanpy.

## Objectives

- Explore gene expression profiles of adult human cardiomyocytes.
- Investigate donor-level variability in gene expression.
- Identify highly expressed and highly variable genes.
- Identify candidate marker genes for atrial and ventricular
  cardiomyocytes relative to other cardiac cell types.

## Dataset

Data source: [Human Cell Atlas Data Portal](https://data.humancellatlas.org/)

Dataset: Heart Cell Atlas v2 (`Global_lognormalised.h5ad`)

| Attribute | Description |
|---|---|
| Total observations | 704,296 |
| Number of genes | 32,732 |
| Number of donors | 25 |
| Donor age range | 20–75 years |
| Anatomical regions | 8 |
| Cell types | 12 |
| Modalities | scRNA-seq, snRNA-seq, Multiome-RNA |

The analysis focuses on the scRNA-seq subset, consisting of
135,698 cells from 7 donors. The atrial and ventricular
cardiomyocyte subsets include 6 donors (3 male and 3 female).

The original dataset was log-normalized before analysis.

## Methodology

### 1. Data Preprocessing
- Load the AnnData dataset.
- Filter observations by sequencing modality.
- Extract atrial and ventricular cardiomyocytes.

### 2. Exploratory Data Analysis
- Examine cell type and donor distributions.
- Assess quality control metrics:
  - Number of detected genes
  - Total counts
  - Mitochondrial gene percentage
- Investigate donor-level variability.

### 3. Gene Expression Analysis
- Identify the top 20 highly expressed genes.
- Compare expression profiles across donors.
- Identify highly variable genes.

### 4. Dimensionality Reduction
- Perform Principal Component Analysis (PCA).
- Visualize gene expression distributions in PCA space.
- Examine explained variance ratios.

### 5. Marker Gene Identification
- Perform differential gene expression analysis using
  the Wilcoxon rank-sum test.
- Rank genes for each cell type against the remaining cell types.
- Visualize candidate marker genes using dot plots and heatmaps.

## Key Findings

### Candidate Cardiomyocyte Marker Genes

| Atrial Cardiomyocytes | Ventricular Cardiomyocytes |
|---|---|
| MYL7 | TNNT2 |
| TNNT2 | TNNI3 |
| TCAP | MB |
| MYL4 | DES |
| ACTC1 | TCAP |
| NPPA | MYL3 |
| DES | CRYAB |
| TNNI3 | MYL2 |
| MB | ACTC1 |
| CRYAB | TNNC1 |

Several highly ranked genes were shared between atrial and
ventricular cardiomyocytes.

Genes such as MYL7, MYL4, and NPPA appeared among the top-ranked
atrial markers, while MYL3, MYL2, and MYH7 appeared among the
top-ranked ventricular markers.

### Donor-Level Variability

Differences in quality control metrics and gene expression
profiles were observed across donors, highlighting the
importance of considering biological and technical variability
in single-cell analysis.

## Technologies

- Python
- Scanpy
- AnnData
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## References

Regev, A., et al. (2017). The Human Cell Atlas.
eLife, 6, e27041.
https://doi.org/10.7554/eLife.27041
