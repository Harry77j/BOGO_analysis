# BOGO-Platform-Analyses: Code and ORFeome Reference File

This repository contains the analysis code (static HTML exports of Jupyter notebooks), computational environment definition, and the **ORFeome reference file** used in the study:

> **A Proteome-Wide Gain-of-Function Atlas Mapping the Landscape of Chemotherapy Response**

---

## 📄 Citation

If you use this code or the ORFeome reference file, please cite the associated preprint:

**Title:** A Proteome-Wide Gain-of-Function Atlas Mapping the Landscape of Chemotherapy Response

**Authors:** Kyeong Beom Jo, Mohammed M. Alruwaili, Da-Eun Kim, Yongjun Koh, Kwontae You, Ji-sun Kim, Hyeyeon Kim, Saba Sane, Yanqi Guo, Atina G. Coté, Nidhi Sahni, Frederick P. Roth, David E. Hill, Jung-Hyun Choi, Hunsang Lee, Kenneth A. Matreyek, Kyle K.-H. Farh, Jong-Eun Park, HyunKyung Kim, Andrei V. Bakin, Dae-Kyum Kim

**Preprint (bioRxiv v4, 2026-11-12):** [10.1101/2025.09.02.673780](https://doi.org/10.1101/2025.09.02.673780)

**Code Archive (Zenodo):** [10.5281/zenodo.23964204](https://doi.org/10.5281/zenodo.23964204)

**Raw Sequencing Data:** [NCBI BioProject PRJNA1353565](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1353565)

---

## 📁 Repository Contents

```text
BOGO_analysis/
├── README.md
├── LICENSE
├── codes/                                           # Static HTML exports of cleaned, syntax-verified Jupyter notebooks
│   ├── 01_ORFeome_Pipeline/
│   │   └── ORFeome_Seq_Pipeline.html                # End-to-end ORFeome-seq pipeline + integrated BH FDR
│   ├── 02_Figure1/
│   │   ├── Fig1_ORF_Coverage_and_Silencing.html     # Longitudinal baseline (Lorenz/Gini) & reporter silencing
│   │   ├── Fig1_Global_Heatmap.html                 # 65-sample drug-response heatmap & pathway enrichment
│   │   ├── Fig1_scRNA-seq.html                      # Scanpy scRNA-seq (UMAP, Leiden, DEG, PROGENy / CollecTRI)
│   │   └── Fig1_bulk_mRNA-seq.html                  # Bulk mRNA-seq DE analysis (Dox vs. DMSO; edgeR / DESeq2)
│   ├── 03_Figure2/
│   │   ├── Fig2_Category_Trends.html                # Functional category trends & biomarker statistics
│   │   ├── Fig2A_Elledge2019_ORF_Benchmark.html     # Elledge Lab (2019, Cell) ORF benchmark (prep + comparison)
│   │   └── Fig2B_Tyer2026_CRISPR_Benchmark.html     # Tyer Lab (2026, bioRxiv) CRISPR benchmark
│   ├── 04_Figure3/
│   │   ├── Fig3_Network_and_Pathways.html           # Fig. 3A–D (similarity network, SAFE, bipartite, cascade)
│   │   └── FigS3_Statistics_and_Controls.html       # Supplementary Fig. S3A–D (stats & proliferation control)
│   ├── 05_Figure4/
│   │   └── Fig4_Survival_Analysis.html              # Fig. 4C/4D Kaplan–Meier survival & cancer-type breakdown
│   └── 06_Figure5/
│       └── Fig5_Combination_Score.html              # Fig. 5 drug synergy / combination score calculation
├── reference/
│   └── 9'1_delta_final.fa.gz                        # hORFeome v9.1 + Δ FASTA reference for ORFeome-seq alignment
└── environment/
    └── BOGO.yml                                     # Conda environment specification
```

> **Note:** Fig. 4E (STRING PPI + Omics Visualizer) was generated in **Cytoscape v3.10.4**, and wet-lab / in vivo plots in Fig. 5A–L were generated in **GraphPad Prism**.

---

## 🛠️ Setup and Requirements

The analysis pipeline requires **Anaconda** (or Miniconda) and is run within a **Conda environment**.

```bash
# Navigate to the environment folder
cd environment/

# Create the environment named 'pipeline'
conda env create -f BOGO.yml

# Activate the new environment
conda activate pipeline
```

---

## Path Convention

All hardcoded local paths in the code were replaced with portable forward-slash relative paths:

- `reference/...` — ORFeome reference sequences (`hORFeome v9.1 + Δ`) and annotation tables
- `data/RQ023682/...` — Main ORFeome-seq screening data
- `data/RQ024478/...` — Bulk mRNA-seq data (Dox vs. DMSO)
- `data/0.Main_Screening/...` — Figure 1–5 intermediate tables
- `data/references/...` — scRNA-seq cell cycle gene list

## Merged / Integrated Scripts

- `FDR_v3` → integrated into `codes/01_ORFeome_Pipeline/ORFeome_Seq_Pipeline.html`
- `Main2A_v2` + `comparison` → merged into `codes/03_Figure2/Fig2A_Elledge2019_ORF_Benchmark.html`
