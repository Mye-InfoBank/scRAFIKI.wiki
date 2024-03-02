# Perfoming QC on AnnData
## Introduction

This wiki aims to be a generalized QC guide for all scRNA seq datasets. It starts with your generated or downloaded read/count matrix with your added metadata. The goal is to filter out bad quality samples, without filtering out rare populations of cells. The usual covariates analyzed for this purpose are percentage of counts from mitochondrial genes, number of genes (features) per barcode, number of total counts (library size/count depth) per barcode. The step before filtering your dataset is to find meaningfull thresholds to exclude outliers. One approach well suited for small datasets is the manual approach via visual outlier search. For larger datasets or several ones it is advised to use an automated approach based on the median absolute deviations within the distribution of the chosen covariates. We also use the term 'barcode' instead of cell following the example of several publications of the Theis lab, as a barcode may mistakenly tag multiple cells (doublet) or may not tag any cells (empty droplet/well) [Current best practices in single‐cell RNA‐seq analysis: a tutorial (Luecken and Theis, 2019)](https://doi.org/10.15252/msb.20188746).

>See [Current best practices in single‐cell RNA‐seq analysis: a tutorial (Luecken and Theis, 2019)](https://doi.org/10.15252/msb.20188746) for examples on the meaning of high or low values in either of the covariates and a good overview on how to perform QC in the paragraph 'quality control' on page 3.

## Manual approach for few or small datasets

### 1. Data pre-processing
- label mitochondrial (mt) genes
- use scanpy [calculate_qc_metrics](https://scanpy.readthedocs.io/en/stable/generated/scanpy.pp.calculate_qc_metrics.html#scanpy-pp-calculate-qc-metrics:~:text=Edit%20on%20GitHub-,scanpy.pp.calculate_qc_metrics,-%EF%83%81) function

> The first step is to calculate the QC covariates e.g. using the scanpy function 'calculate_qc_metrics', which can also calculate the proportions of counts for specific gene populations. setting log1p to True also logtransformes the counts and saves them into a new column in obs.

```python
adata.var['mt'] = adata.var_names.str.startswith('MT-')
sc.pp.calculate_qc_metrics(adata, qc_vars=['mt'], percent_top=None, log1p=True, inplace=True)
```

### 2. Visualization of data

- violin plots of covariates
- histograms of feature count and total counts
- scatter plot of all covariates

>To visualize your data before filtering you can plot violin plots of the three covariates:

```python
sc.pl.violin(adata, ['n_genes_by_counts', 'total_counts', 'pct_counts_mt'], jitter=0.4, multi_panel=True)
```
#### Example histogram of violin plots:

![violin_plots](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/7a786e5f-f430-4840-8a26-1e1f1f4a5879)


>Also have a look at a scatter plot of all 3 covariates together as you want to consider them jointly:

```python
sc.pl.scatter(adata, x='total_counts', y='n_genes_by_counts', color='pct_counts_mt')
```
#### Example histogram of joint scatter plot and log version:

![scatterplot_mitos_lines](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/a9d1af0f-370b-472e-8e6a-179ef0fc471b)
![log_scatter_mitos_lines](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/e9b94f2a-d4a6-4158-839c-34649625ca64)

> Have a look at this figure with the chosen thresholds (red line) for your manual thresholding (also from [Current best practices in single‐cell RNA‐seq analysis: a tutorial (Luecken and Theis, 2019)](https://doi.org/10.15252/msb.20188746)):

![Link to explanatory figure for QC threshholding.](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/d9a28506-dda9-4591-bdc2-decf25438e24)


> look at the histplots to remove outliers (you can subset your data to 'zoom in').

```python
p1 = sns.histplot(adata.obs['total_counts'])
plt.show()
p3 = sns.histplot(adata.obs['total_counts'][adata.obs['total_counts']<2000], bins = 40)
plt.show()
```
#### Example histogram of total counts and 'zoom' into counts below 2000

![hist_total_count](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/e22df34d-4cb4-4250-ba60-58365b464e62)
![hist_total_count_below_3000](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/da7e5aaa-0347-4b61-9130-ca04b2ed241a)

> You can also have a look on the log distribution of your counts, as single cell expression data can be heavily skewed (lots of zeros) and to stabilize variation within groups.

#### Example histogram of log total counts and proportion of cell types

![log_n_counts](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/9c108cd0-0a53-436a-b2a9-f6100c73a22a)

>As [Germain et al. 2020](https://doi.org/10.1186/s13059-020-02136-7) found out in their study, manual quality controls varies on populations (have a look at the Figure 3 A):
![population thresholding](https://media.springernature.com/full/springer-static/image/art%3A10.1186%2Fs13059-020-02136-7/MediaObjects/13059_2020_2136_Fig3_HTML.png?as=webp)

We can confirm this with our example dataset (Zeve_data), but of course cell population information are not available at time of QC. But keep that in mind while looking at your data - you can always come back later and apply a more stringent threshhold.

![pops_log_counts](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/6b955ea5-f755-4fcd-90ad-1a47437ac64b)

#### Example histogram of feature counts and 'zoom' into counts below 2000

![hist_genes_count](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/a8f9c5a0-3401-4cfc-bbd1-802fbe786c8f)
![hist_genes_count_below_2000](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/88889187-76a6-4aa1-b9fa-2ae9771e2f97)

#### Example histogram of log feature counts and proportion of cell types

![log_gene_counts](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/b7e40220-ccdc-47df-b70f-3fb1c240affd)
![log_gene_counts_pops](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/39b73135-5b74-4dc9-9e62-56e9f2dad3a5)

### 3. Filter with manually set thresholds

- filter cells with high fraction of mitochondrial genes
- filter cells with low feature count (not enough genes expressed)
- filter cells with low total count (not enough reads captured or sequenced)
- filter cells with too many total counts ( probably doublets, but doublet removal is also handled by SIMBA🦁, so not necessary here)
- filter genes expressed in only a few cells (optional, SIMBA🦁 will have a threshold of at least 10 cells lateron anyways but over all datasets included for the atlas)

> Perform QC filtering (e.g. filtering out cells with > 20 % mitochondrial genes, cells with less than 370 genes and less than 1350 total counts and genes expressed in less than 2 samples):

```python
print(f'Total number of cells: {adata.n_obs}')
print(f'Total number of genes: {adata.n_vars}')
 
adata = adata[adata.obs['pct_counts_mt'] < 20]
print(f'Number of cells after MT filter: {adata.n_obs}')

sc.pp.filter_cells(adata, min_genes = 370)
print(f'Number of cells after gene filter: {adata.n_obs}')

sc.pp.filter_cells(adata, min_counts=1350)
print(f'Number of cells after count filter: {adata.n_obs}')

sc.pp.filter_genes(adata, min_cells=2)
print(f'Number of genes after cell filter: {adata.n_vars}')
```

> Then look at the plots again --> do they look more uniformely distributed? If not you can adapt your thresholds more accurately.

#### scatter after filtering

![scatterplot_mitos_after_filter](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/d8b3dfd8-fd89-4117-afd5-b9cbb829d65f)

Here, cells with low gene counts or small library size do not all have high mitochondrial gene fraction --> not necessarily dying or low quality cells.

![scatterplot_log_after_filter](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/e09a5a75-101b-477b-be5d-86a50977b853)

This is even more visible in the log plot. For us this looks like our dataset is ready for the SIMBA🦁 pipeline!

## Automated approach for several datasets or large ones (based on [Heumos et al. 2023](https://doi.org/10.1038/s41576-023-00586-w) and [Germain et al. 2020](https://doi.org/10.1186/s13059-020-02136-7))

### In Python

To account for the changes in quality between your datasets, a relative approach is prefered to an absolute one. A good method for relative quality filtering is the MAD (median absolute deviation). A deviation between 3-5 is usually seen as good practice.

>MAD = median(|X_i - median(X)|) with \(X_i\) being the respective QC metric of an observation

The first step in automated QC is the same as in the manual one. Here we will always look at log transformed feature and total counts.

>"A log-transformation is used to improve resolution at small values when type="lower" and to avoid negative thresholds that would be meaningless for a non-negative metric. Furthermore, it is not uncommon for the distribution of library sizes to exhibit a heavy right tail; the log-transformation avoids inflation of the MAD in a manner that might compromise outlier detection on the left tail. (More generally, it makes the distribution seem more normal to justify the 99% rationale mentioned above.) The function will also do the same for the log-transformed number of expressed genes." ([Orchestrating single-cell analysis with Bioconductor, Amezquita, 2021](https://doi.org/10.1038/s41592-019-0654-x))

```python
adata.var["mt"] = adata.var_names.str.startswith("MT-")
sc.pp.calculate_qc_metrics(adata, qc_vars=["mt"], inplace=True, percent_top=[20],log1p=True)
```

>"An important risk  of excluding cells on the basis of their distance from the whole distribution of cells on  some properties (e.g., library size) is that these properties tend to have different distributions across subpopulations. As a result, thresholds in terms of number of MADs from  the whole distribution can lead to strong biases against certain subpopulations" ([Germain et al. 2020](https://doi.org/10.1186/s13059-020-02136-7)) They found that a "relatively mild filtering provided a good trade-off, often leading to high clustering performance while retaining most of the cells in each subpopulation" and they defined the following default set of filters in which cells are excluded if they are outliers in at least 2:

- log10_total_counts >2.5 MADs or <5 MADs, 
- log10_total_features >2.5MADs or <5MADs,
- pct_counts_in_top_20_features > or <5MADs,
- pct_counts_Mt >2.5 MADs and >8%.

>They also found that "Removal of ribosomal genes robustly reduced the quality of the clustering, suggesting that they represent real biological differences between subpopulations. Removing mitochondrial genes and restricting to protein-coding genes had a very mild impact."([Germain et al. 2020](https://doi.org/10.1186/s13059-020-02136-7))

Then define the function 'is_outlier':

```python
def is_outlier(adata, metric: str, nmads: int):
    M = adata.obs[metric]
    outlier = (M < np.median(M) - nmads * median_abs_deviation(M)) | 
    (np.median(M) + nmads * median_abs_deviation(M) < M)
    return outlier
```

Then apply it to your data:

```python
adata.obs["outlier"] = (
    is_outlier(adata, "log1p_total_counts", 5)
    | is_outlier(adata, "log1p_n_genes_by_counts", 5)
    | is_outlier(adata, "pct_counts_in_top_20_genes", 5)
)
adata.obs.outlier.value_counts()
```
For the mitochondrial gene fraction You can use the same function but apply an additional threshold:

```python
adata.obs["mt_outlier"] = is_outlier(adata, "pct_counts_mt", 3) | (
adata.obs["pct_counts_mt"] > 8
)
adata.obs.mt_outlier.value_counts()
```

Now have a look at how many cells were filtered out:

```python
print(f"Total number of cells: {adata.n_obs}")
adata = adata[(~adata.obs.outlier) & (~adata.obs.mt_outlier)].copy()

print(f"Number of cells after filtering of low quality cells: {adata.n_obs}")
```
And finally plot the filtered data:

```python
p1 = sc.pl.scatter(adata, "total_counts", "n_genes_by_counts", color="pct_counts_mt")
```

#### populations after filtering - fixed MAD vs manual approach:

To compare our manual thresholding with the MAD generalized thresholding, we plotted all population and covariates subplots together:
![all_pops_MADvsmanual](https://github.com/Mye-InfoBank/SIMBA/assets/52698566/e9306bd0-6908-4a65-8bac-06b9ff38b6eb)

The MAD version excluded more cells based on their gene counts while we excluded more cells based on the total counts. Still, both methods did not exclude a cell type entirely or even reduced it dramatically - in this example both methods are quite comparable.


    Total number of cells: 25673
    Total number of genes: 36610

manual:

    Number of cells after MT filter: 20371
    Number of cells after gene filter: 20188
    Number of cells after count filter: 19376
    Number of genes after cell filter: 26632

MAD:

    Number of cells after MT filter: 20067 
    Number of cells after filtering of low quality cells: 18221

### automated visually aided threshholding with shiny

For a even more generalized and easier approach, we developed a UI where you can upload your dataset and median and MADs are calculated and visualized by lines in a plot for each covariate. This way you can use the best fitting MAD threshold for your data for each covariate without having to rely on trial-and-error and potentially excluding a population. We based this idea on 'pipeComp, a general framework for the evaluation of computational pipelines, reveals performant single cell RNA-seq preprocessing tools' ([Germain et al. 2020](https://doi.org/10.1186/s13059-020-02136-7)). ['Link to Shiny'](https://exbio.wzw.tum.de/simba-qc/)