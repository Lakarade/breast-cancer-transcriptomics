# Breast Cancer Transcriptomic Analysis

## Project Overview

This project investigates gene expression differences between estrogen receptor-positive (ER+) breast cancer primary tumour samples and their matched adjacent uninvolved breast tissue samples using publicly available RNA-sequencing data.

The analysis focuses on identifying genes with significant expression differences across matched tumour–adjacent tissue pairs using statistical analysis and functional enrichment.

**Research question:**

Which genes show significant differences in expression between ER-positive breast tumour samples and their matched adjacent uninvolved tissue samples?

## Dataset

- **Source:** Gene Expression Omnibus (GEO), NCBI
- **GEO Accession:** [GSE58135](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE58135)
- **Publication PMID:** 24929677
- **Data type:** RNA sequencing
- **Expression data:** FPKM
- **Selected samples:** 40 samples
- **Matched pairs:** 20 tumour–adjacent tissue pairs

The original dataset contains multiple breast cancer subtypes, cell lines and tissue samples. This project focuses specifically on 20 matched pairs of ER-positive primary tumour and adjacent uninvolved tissue samples.

Adjacent uninvolved tissue should not be interpreted as equivalent to tissue from healthy individuals.

## Methodology

The analysis was performed using Python in Jupyter Notebook.

### 1. Data collection and preprocessing

- Downloaded publicly available expression data from GEO.
- Extracted gene-level FPKM expression files.
- Selected the 40 samples corresponding to 20 matched pairs.
- Constructed a gene expression matrix.
- Checked sample identities and tumour–adjacent tissue pairing.
- Applied log2(FPKM + 1) transformation.

### 2. Paired differential expression analysis

For each matched pair, expression differences were calculated as:

**Tumour expression − Adjacent tissue expression**

A paired Wilcoxon signed-rank test was performed independently for each gene.

The Benjamini–Hochberg procedure was used to correct for multiple hypothesis testing.

Genes with an adjusted p-value (FDR) below 0.05 were considered statistically significant.

### 3. Direction of expression

- Positive mean difference: higher expression in tumour tissue.
- Negative mean difference: lower expression in tumour tissue.
- FDR ≥ 0.05: not statistically significant.

### 4. Visualisation and functional analysis

The project includes:

- Volcano plot for differential expression.
- Heatmap of selected differentially expressed genes.
- Gene-level result tables.
- Gene Ontology Biological Process enrichment analysis.
- Focused exploratory analysis of selected candidate genes, including CD36.

## Key Results

A total of 51,652 genes were tested across 20 matched pairs.

| Metric | Result |
|---|---:|
| Total genes tested | 51,652 |
| Significant genes (FDR < 0.05) | 10,099 |
| Upregulated genes | 3,574 |
| Downregulated genes | 6,525 |
| Not significant | 41,553 |

### Exploratory CD36 analysis

CD36 showed lower expression in tumour tissue across 18 of the 20 matched pairs.

- Mean paired difference: -3.2171
- Median paired difference: -3.4955
- Wilcoxon adjusted p-value: 0.000256

These findings describe an expression pattern in this dataset. They do not establish causality or clinical biomarker validity.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Statsmodels
- g:Profiler

## Repository Structure

```text
cancer-transcriptomics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── Breast_Cancer_Transcriptomics_Final.ipynb
│
├── results/
│   ├── differential_expression_results.csv
│   ├── ER_positive_full_differential_expression.csv
│   ├── ER_positive_significant_genes.csv
│   ├── ER_positive_upregulated_genes.csv
│   ├── ER_positive_downregulated_genes.csv
│   ├── ER_positive_volcano_plot.png
│   └── ER_positive_top30_heatmap.png
│
├── scripts/
│
└── README.md
```

## How to Reproduce the Analysis

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd cancer-transcriptomics
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Ubuntu/WSL:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyterlab gprofiler-official
```

### 4. Launch JupyterLab

```bash
python -m jupyter lab
```

Open the final notebook inside the `notebooks` folder and execute the cells from beginning to end.

The original GEO expression files are available from the GSE58135 accession.

## Limitations

- The analysis uses processed FPKM expression values rather than raw sequencing counts.
- Adjacent uninvolved tissue is not equivalent to healthy control tissue.
- The study uses 20 matched pairs, which limits the sample size.
- Bulk tissue expression may be influenced by differences in cellular composition.
- Statistical association does not establish biological causality.
- Gene Ontology terms may overlap and should be interpreted in the context of their hierarchical structure.
- Gene annotations and enrichment results depend on the annotation resources used.

## Project Objective

This project demonstrates an end-to-end computational biology workflow involving public dataset retrieval, expression data preprocessing, matched-pair statistical analysis, multiple-testing correction, data visualisation and functional enrichment.

The objective is to develop practical bioinformatics skills while exploring transcriptomic patterns associated with ER-positive breast cancer.