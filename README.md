
# Breast Cancer Multi-omics Integration with Topological Data Analysis (TDA)

This repository contains the full pipeline used in our study on **breast cancer multi-omics integration**.
We combine **transcriptomics (RNA-seq)** and **proteomics** data from **TCGA-BRCA**, perform systematic **data preprocessing, dimensionality reduction (PCA), persistent homology analysis, extraction of tumor-specific topological features, biological interpretation, and machine learning classification**.

The workflow demonstrates how **topological data analysis (TDA)** can reveal novel tumor-specific patterns that are not easily captured by conventional statistical methods.

---

## Repository Structure

```
src/
┣ step1_preprocessing/       # Data preparation: merging, log2, z-score, gene filtering
┣ step2_pca/                 # PCA for transcriptomics & proteomics (Normal/Tumor)
┣ step3_integration/         # Multi-omics integration (Normal + Tumor PCA scores)
┣ step4_ph/                  # Vietoris–Rips complexes + Persistent Homology (Ripser, Gudhi)
┣ step5_comparison/          # Distance metrics (bottleneck, Wasserstein) between Normal vs Tumor
┣ step6_unique_features/     # Extraction of tumor-specific topological intervals
┣ step7_bio_mapping/         # Mapping unique topological features to PCs, genes, and proteins
┣ step8_ml/                  # ML models (Logistic, SVM, Random Forest) using topological features
data/                        # (empty) Instructions for downloading raw TCGA data
results/                     # Auto-generated intermediate & final outputs
README.md                    # Project documentation
requirements.txt             # Python dependencies
environment.yml              # Conda environment
LICENSE                      # Open-source license
```

---

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/DrJeni-TDA/BreastCancer-TDA-Integration.git
cd BreastCancer-TDA-Integration

### Option 1
pip install -r requirements.txt

### Option 2
# Create environment
conda env create -f environment.yml

# Activate environment
conda activate breast_cancer_tda
```

---

## Data

We used **TCGA-BRCA (Breast Invasive Carcinoma)** datasets:

* **Transcriptomics (RNA-seq)**: FPKM → TPM → log2 normalization → z-score
* **Proteomics**: log2 normalization → missing value imputation → z-score

Raw data can be downloaded from the **GDC Data Portal**:
 [https://portal.gdc.cancer.gov/](https://portal.gdc.cancer.gov/)

Due to licensing restrictions, raw TCGA files are **not included** in this repository.
Instead, we provide the **scripts** required to preprocess and reproduce all results once the data is downloaded.

---

## Pipeline Overview

1. **Step 1 – Preprocessing**

   * Merging transcriptomics/proteomics samples
   * Log2 transform and z-score normalization
   * Filtering low-variance genes
   * Removing non-coding RNAs and pseudogenes
   * Quality control plots (boxplots, density, PCA)

2. **Step 2 – PCA**

   * Principal Component Analysis (PCA) separately on transcriptomics and proteomics (Normal/Tumor)
   * Extraction of top contributing genes/proteins per PC
   * Scree plots, cumulative variance plots, outlier detection

3. **Step 3 – Integration**

   * Merge PCA scores from transcriptomics + proteomics
   * Separate Normal and Tumor integrated datasets

4. **Step 4 – Persistent Homology**

   * Build Vietoris–Rips complexes on integrated PCs
   * Compute persistent homology using **Ripser** and **Gudhi**
   * Generate persistence diagrams, barcodes, and Betti curves

5. **Step 5 – Normal vs Tumor Comparison**

   * Compute **bottleneck distance** and **Wasserstein distance** between Normal and Tumor persistence diagrams
   * Identify structural differences in H0 (connected components) and H1 (loops)

6. **Step 6 – Tumor-Specific Topological Features**

   * Extract unique tumor-only persistence intervals
   * Filter by persistence thresholds
   * Output tumor-specific barcodes and diagrams

7. **Step 7 – Biological Mapping**

   * Link tumor-specific topological features to principal components
   * Map PCs back to **top genes and proteins** using PCA loadings
   * Generate lists of candidate tumor-associated genes and proteins

8. **Step 8 – Machine Learning**

   * Convert persistence diagrams → **per-sample topological features (delta-Betti curves)**
   * Train classifiers:

     * Logistic Regression (elastic-net)
     * SVM (linear & RBF)
     * Random Forest
   * Evaluate via **Leave-One-Patient-Out (LOPO) cross-validation**
   * Metrics: AUC, Accuracy, Brier score

---

## Reproducibility Notes

* All scripts are modular and stored in `src/stepX_*` directories.
* Input/output paths can be changed at the top of each script.
* Each step saves its own intermediate outputs (Excel, CSV, plots).
* Running steps sequentially will reproduce the full pipeline from raw TCGA files to machine learning results.

---

## Citation

If you use this code or pipeline, please cite our paper:

```
[Your Paper Citation Here]
```

---

## License

This project is released under the **MIT License** (see `LICENSE`).
You are free to use, modify, and distribute the code with attribution.

---
