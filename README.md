<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:0284c7&height=180&section=header&text=BOGO_analysis&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Proteome-Wide%20Gain-of-Function%20Atlas%20%C2%B7%20Chemotherapy%20Response%20Pipeline&descSize=16&descAlignY=62" width="100%" alt="BOGO_analysis Banner"/>

[![Preprint](docs/badges/preprint.svg)](https://doi.org/10.1101/2025.09.02.673780)
[![Zenodo](docs/badges/zenodo.svg)](https://doi.org/10.5281/zenodo.23964204)
[![NCBI SRA](docs/badges/sra.svg)](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1353565)
[![Interactive Portal](docs/badges/portal.svg)](https://harry77j.github.io/publications/bogo/)
[![Conda Env](docs/badges/conda.svg)](#quick-start)
[![License: MIT](docs/badges/license.svg)](LICENSE)

<br/><br/>

[Workflow](#-analysis-workflow) • [Quick Start](#-quick-start) • [Modules](#-analysis-modules) • [Data & Paths](#-data--path-convention) • [Citation](#-citation) • [License](#license)

</div>

> **Study:** Analysis code (static HTML exports of cleaned, syntax-verified Jupyter notebooks), Conda environment specification, and the **hORFeome v9.1 + Δ reference file** for **"A Proteome-Wide Gain-of-Function Atlas Mapping the Landscape of Chemotherapy Response"**. Explore results interactively at **[GOF Atlas Portal ↗](https://harry77j.github.io/publications/bogo/)**.

---

## 🏗️ Analysis Workflow

<p align="center">
  <img src="docs/architecture.svg" width="100%" alt="BOGO Analysis End-to-End Workflow"/>
</p>

---

## ⚡ Quick Start

Requires **Anaconda** or **Miniconda**.

```bash
git clone https://github.com/Harry77j/BOGO_analysis.git
cd BOGO_analysis

# Create and activate the 'pipeline' environment
conda env create -f environment/BOGO.yml
conda activate pipeline
```

| Core Component | Pinned Version |
| :--- | :---: |
| **Environment Name** | `pipeline` (`environment/BOGO.yml`) |
| **Python / R** | `3.11.9` / `4.3.1` |
| **Scientific Stack** | `numpy 2.1.3` · `scipy 1.15.2` · `scikit-learn 1.6.1` · `pandas 2.2.3` · `statsmodels 0.14.4` |
| **Bioinformatics & DE** | `bioconductor-deseq2 1.42.0` · `bioconductor-apeglm 1.24.0` |
| **Dimensionality & Plots** | `umap-learn 0.5.7` · `hdbscan 0.8.40` · `plotly 6.0.0` · `seaborn 0.13.2` |

---

## 📊 Analysis Modules

| Module | Notebook Export(s) | Scope & Key Methods |
| :--- | :--- | :--- |
| **`01_ORFeome_Pipeline`** | `ORFeome_Seq_Pipeline.html` | End-to-end ORFeome-seq pipeline against `hORFeome v9.1 + Δ` with integrated BH FDR |
| **`02_Figure1`** | `Fig1_ORF_Coverage_and_Silencing.html`<br>`Fig1_Global_Heatmap.html`<br>`Fig1_scRNA-seq.html`<br>`Fig1_bulk_mRNA-seq.html` | Longitudinal baseline (Lorenz/Gini) & reporter silencing; 65-sample drug-response heatmap; Scanpy scRNA-seq (`UMAP`, `Leiden`, `PROGENy` / `CollecTRI`); bulk mRNA-seq DE (`Dox vs. DMSO`, `edgeR` / `DESeq2`) |
| **`03_Figure2`** | `Fig2_Category_Trends.html`<br>`Fig2A_Elledge2019_ORF_Benchmark.html`<br>`Fig2B_Tyer2026_CRISPR_Benchmark.html` | Functional category trends & biomarker statistics; benchmarks vs. Elledge Lab (`2019, Cell`, ORF) and Tyer Lab (`2026, bioRxiv`, CRISPR) |
| **`04_Figure3`** | `Fig3_Network_and_Pathways.html`<br>`FigS3_Statistics_and_Controls.html` | Similarity network, `SAFE` enrichment, bipartite/cascade plots (`Fig. 3A–D`), and proliferation controls (`Fig. S3A–D`) |
| **`05_Figure4`** | `Fig4_Survival_Analysis.html` | Kaplan–Meier survival & cancer-type breakdown (`Fig. 4C/4D`) |
| **`06_Figure5`** | `Fig5_Combination_Score.html` | Drug synergy and combination score calculation (`Fig. 5`) |

<details>
<summary><b>Full Repository Tree</b></summary>

```text
BOGO_analysis/
├── README.md
├── LICENSE
├── docs/                                            # README banner diagram & badges
├── codes/
│   ├── 01_ORFeome_Pipeline/
│   │   └── ORFeome_Seq_Pipeline.html
│   ├── 02_Figure1/
│   │   ├── Fig1_ORF_Coverage_and_Silencing.html
│   │   ├── Fig1_Global_Heatmap.html
│   │   ├── Fig1_scRNA-seq.html
│   │   └── Fig1_bulk_mRNA-seq.html
│   ├── 03_Figure2/
│   │   ├── Fig2_Category_Trends.html
│   │   ├── Fig2A_Elledge2019_ORF_Benchmark.html
│   │   └── Fig2B_Tyer2026_CRISPR_Benchmark.html
│   ├── 04_Figure3/
│   │   ├── Fig3_Network_and_Pathways.html
│   │   └── FigS3_Statistics_and_Controls.html
│   ├── 05_Figure4/
│   │   └── Fig4_Survival_Analysis.html
│   └── 06_Figure5/
│       └── Fig5_Combination_Score.html
├── reference/
│   └── 9'1_delta_final.fa.gz                        # hORFeome v9.1 + Δ FASTA reference
└── environment/
    └── BOGO.yml                                     # Conda environment specification ('pipeline')
```

</details>

---

## 📁 Data & Path Convention

All hardcoded local paths were replaced with portable forward-slash relative paths:

| Path | Contents |
| :--- | :--- |
| **`reference/`** | ORFeome reference sequences (`hORFeome v9.1 + Δ`, included as `9'1_delta_final.fa.gz`) and annotation tables |
| **`data/RQ023682/`** | Main ORFeome-seq screening data |
| **`data/RQ024478/`** | Bulk mRNA-seq data (`Dox vs. DMSO`) |
| **`data/0.Main_Screening/`** | Intermediate tables for Figures 1–5 |
| **`data/references/`** | scRNA-seq cell-cycle gene list |

> **Raw Sequencing Data:** Available under NCBI BioProject [`PRJNA1353565`](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1353565).

---

## 📄 Citation

If you use this code or the ORFeome reference file, please cite the associated preprint:

**Title:** A Proteome-Wide Gain-of-Function Atlas Mapping the Landscape of Chemotherapy Response

**Authors:** Kyeong Beom Jo, Mohammed M. Alruwaili, Da-Eun Kim, Yongjun Koh, Kwontae You, Ji-sun Kim, Hyeyeon Kim, Saba Sane, Yanqi Guo, Atina G. Coté, Nidhi Sahni, Frederick P. Roth, David E. Hill, Jung-Hyun Choi, Hunsang Lee, Kenneth A. Matreyek, Kyle K.-H. Farh, Jong-Eun Park, HyunKyung Kim, Andrei V. Bakin, Dae-Kyum Kim

| Resource | Link |
| :--- | :--- |
| **Preprint (bioRxiv v4, 2026-11-12)** | [`10.1101/2025.09.02.673780`](https://doi.org/10.1101/2025.09.02.673780) |
| **Code Archive (Zenodo)** | [`10.5281/zenodo.23964204`](https://doi.org/10.5281/zenodo.23964204) |
| **Raw Sequencing Data (NCBI)** | [`PRJNA1353565`](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1353565) |
| **Interactive Portal (GOF Atlas)** | [`harry77j.github.io/publications/bogo/`](https://harry77j.github.io/publications/bogo/) |
| **Related Benchmark Suite** | [`Harry77j/GOF_embedding`](https://github.com/Harry77j/GOF_embedding) |

---

## License

Released under the [MIT License](LICENSE). Copyright (c) 2025 Kyeong Beom Jo.
