# PCA_Gene_Expression

PCA (Principal Component Analysis) on breast cancer gene expression data to reproduce Figure 1 from the Nature Primer on PCA (Ringnér, 2008).

## Dataset

The data comes from GEO dataset [GSE5325](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE5325), which contains gene expression profiles for 105 breast cancer patients. Each patient is labelled as:

- `1` — ER+ (estrogen receptor positive)
- `0` — ER- (estrogen receptor negative)

Three data files are used:

- `data/class.tsv` — patient labels
- `data/filtered.tsv.gz` — expression matrix (105 patients × 16174 genes)
- `data/columns.tsv.gz` — gene ID to gene name mapping

## What the notebook does

1. Loads the expression matrix and class labels
2. Extracts expression values for two genes:
   - **XBP1** (gene ID: 4404)
   - **GATA3** (gene ID: 4359)
3. Generates a scatter plot of XBP1 vs GATA3 colored by ER status (Figure 1a)
4. Runs PCA on the two-gene matrix after standardization
5. Projects all 105 patients onto PC1 and generates a dot plot separated by ER status (Figure 1c)

## Results

- PC1 captures **77.9%** of the variance in the two-gene matrix
- ER+ and ER- patients show clear separation along PC1, consistent with the original paper

## How to run

```bash
jupyter notebook PCA_Gene_Expression.ipynb
```

Run all cells in order.

## Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn
```
