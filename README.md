# 🧬 Tumor–Normal Differential Expression, Pathway Analysis, and ML Classifier  
## TCGA-BRCA Breast Cancer RNA-seq Project

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Bioinformatics](https://img.shields.io/badge/Domain-Bioinformatics-green.svg)
![Machine Learning](https://img.shields.io/badge/ML-Tumor_vs_Normal-orange.svg)
![TCGA](https://img.shields.io/badge/Data-TCGA--BRCA-purple.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

---

## 👥 Team Members

| Name | Student ID |
|---|---|
| Hritik Vivek Patil | 1002244075 |
| Akhilesh Arunkumar Kumbhar | 1002248929 |

---

## 📌 Project Overview

This repository contains an end-to-end **bioinformatics and machine learning pipeline** for analyzing RNA-seq gene expression data from the **TCGA Breast Invasive Carcinoma dataset (TCGA-BRCA)**.

The project starts from raw TCGA-BRCA **STAR-Counts RNA-seq files** and performs:

- Differential Expression Analysis using **PyDESeq2**
- Hallmark Pathway Enrichment Analysis using **GSEApy**
- Single-sample pathway activity scoring using **ssGSEA**
- Tumor vs normal classification using:
  - Logistic Regression
  - Random Forest Classifier

The main objective is to identify whether a small, interpretable set of genes or biological pathways can accurately distinguish **primary breast tumor samples** from **solid tissue normal samples**.

---

## 🎯 Project Goal

The goal of this project is to combine **statistical genomics**, **pathway biology**, and **machine learning** to answer the following question:

> Can gene expression signatures and pathway-level features accurately classify breast tumor samples versus normal tissue samples?

This project demonstrates how RNA-seq data can be transformed into biologically meaningful insights and predictive models.

---

## 🧪 Key Analyses Performed

### 1. Data Collection

RNA-seq STAR-Counts files are downloaded directly from the **NCI Genomic Data Commons (GDC) Files API**.

Only open-access files are used.

### 2. Preprocessing

The pipeline creates clean sample-level metadata and a gene expression count matrix.

Main preprocessing steps include:

- Downloading TCGA-BRCA STAR-Counts files
- Extracting gene expression counts
- Creating metadata for tumor and normal samples
- Filtering low-expression genes
- Preparing count matrices for downstream analysis

### 3. Differential Expression Analysis

Differential expression analysis is performed using **PyDESeq2**, a Python implementation inspired by DESeq2.

The analysis identifies genes that are significantly upregulated or downregulated between:

- Primary Tumor samples
- Solid Tissue Normal samples

### 4. Hallmark Pathway Enrichment

Gene Set Enrichment Analysis is performed using **GSEApy** with Hallmark gene sets.

This helps identify major biological processes enriched in tumor or normal samples.

### 5. ssGSEA Pathway Scoring

Single-sample GSEA is used to calculate pathway activity scores for each sample.

These pathway-level features are then used as input for machine learning models.

### 6. Machine Learning Classification

Two machine learning models are trained and evaluated:

- Logistic Regression
- Random Forest Classifier

The models are tested using both:

- Gene-level expression features
- Pathway-level ssGSEA features

---

## 🧬 Dataset Information

| Item | Description |
|---|---|
| Project | TCGA Breast Invasive Carcinoma |
| Project ID | TCGA-BRCA |
| Source | NCI Genomic Data Commons |
| Data Category | Transcriptome Profiling |
| Data Type | Gene Expression Quantification |
| Workflow Type | STAR - Counts |
| Sample Types | Primary Tumor and Solid Tissue Normal |
| Access Type | Open-access RNA-seq counts |

For this project, a subset of **80 STAR-Counts files** is used.  
This number can be changed in the notebook using the `MAX_FILES` variable.

Raw GDC data files are **not stored in this GitHub repository**.  
They are downloaded automatically when the notebook is executed.

---

## 📁 Repository Structure

```text
Tumor-Normal-Differential-Expression-TCGA-BRCA/
│
├── Bioinformatics_Course_Project.ipynb
│   └── Main Google Colab notebook for the full pipeline
│
├── Final_Report_Bioinformatics.docx
│   └── Final written report with background, methodology, results, and discussion
│
├── README.md
│   └── Project documentation
│
├── ai_usage.md
│   └── Explanation of AI tool usage and verification
│
├── tcga_brca_star_metadata.csv
│   └── Sample-level metadata table
│
├── tcga_brca_star_counts_matrix.csv
│   └── Raw counts matrix
│
├── tcga_brca_star_counts_filtered.csv
│   └── Filtered count matrix used for DE and ML
│
├── tcga_brca_deseq2_results.csv
│   └── Differential expression results
│
├── tcga_brca_gsea_hallmark_results.csv
│   └── Hallmark pathway enrichment results
│
├── metrics_genes_logreg.csv
├── metrics_genes_rf.csv
├── metrics_path_logreg.csv
├── metrics_path_rf.csv
│   └── Cross-validation metrics for each model
│
├── metrics_summary_all_models.csv
│   └── Summary of model performance
│
├── logreg_top_genes_positive.csv
├── logreg_top_genes_negative.csv
│   └── Top gene-level logistic regression features
│
├── logreg_top_pathways_positive.csv
├── logreg_top_pathways_negative.csv
│   └── Top pathway-level logistic regression features
│
├── gsea_hallmark/
│   └── GSEApy Hallmark enrichment output folder
│
└── ssgsea_hallmark/
    └── ssGSEA pathway scoring output folder
