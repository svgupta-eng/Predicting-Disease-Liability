# Predicting Disease Liability: Chromosome 22 eQTL Mapping & Polygenic Risk Score (PRS) Pipeline

This repository contains the computational pipeline for single-gene and chromosome-wide *cis*-eQTL mapping, p-value threshold tuning across deterministic sample splits (80% Train / 10% Tune / 10% Test), evaluating out-of-sample gene expression prediction (R^2), and calculating Height Polygenic Risk Scores (PRS) using 1000 Genomes reference genotypes.

---

## 1. Environment & Software Dependencies

### System Binaries
* **PLINK 2** (`v2.0.0-b.1-dev`): Located at `./bin/plink2`. Grant execution permissions before running:
  ```bash
  chmod +x ./bin/plink2
  ```

### Python Dependencies
* **Python Version**: `3.10+`
* **Required Libraries**: `pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`, `seaborn`, `jupyterlab`

```bash
pip install pandas numpy scipy statsmodels matplotlib seaborn jupyterlab
```

---

## 2. Data Access & Directory Layout

* **`data/raw/`**: 1000 Genomes EUR Phase 3 Chr 22 genotypes (`1000G.EUR.22.bed`, `.bim`, `.fam`), GeUVADIS RNA-seq expression (`GD462.GeneQuantRPKM.50FN.samplename.resk10.txt.gz`), gene annotations (`gene_annot.txt.gz`), and Height GWAS summary statistics (`Height.gwas.txt.gz`).
* **`data/processed/`**: Reference allele frequencies (`1000G.EUR.1_freqs.afreq`, `1000G.EUR.22_freq.afreq`), single-gene extracted genotypes (`1000G.EUR.22.GeneX*`), and deterministic sample splits (`train_80.txt`, `tune_10.txt`, `test_10.txt`).

```text
Predicting-Disease-Liability/
├── bin/
│   └── plink2
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── checkpoint.ipynb
├── src/
├── results/
│   ├── tables/
│   │   ├── chr22_protein_coding_eQTLs.txt
│   │   └── train_summary_stats.txt
│   └── figures/
├── .gitignore
├── AI_USE.md
└── README.md
```

---

## 3. Reproduction & Execution Instructions

1. **Clone the repository and verify PLINK 2:**
   ```bash
   git clone [https://github.com/svgupta-eng/Predicting-Disease-Liability.git](https://github.com/svgupta-eng/Predicting-Disease-Liability.git)
   cd Predicting-Disease-Liability
   chmod +x ./bin/plink2
   ./bin/plink2 --version
   ```

2. **Run the analysis notebook:**
   ```bash
   jupyter lab notebooks/checkpoint.ipynb
   ```
   Execute all cells sequentially to perform sample alignment, single-gene *cis*-eQTL OLS regression, p-value threshold tuning (`1, 0.05, 0.01, 0.001, 1e-05`), held-out test evaluation, chromosome-wide protein-coding eQTL evaluation, and Height GWAS PRS scoring.
