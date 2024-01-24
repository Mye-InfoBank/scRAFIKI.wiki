This page should contain a comprehensive guide on how to preprocess datasets for usage with SIMBBA:

# Loading the Anndata object

For all of the samples of the dataset you will need:
- matrix.mtx : containing the gene expression matrix
- features/genes.tsv : containing the gene names and counts
- barcodes file : containing the barcodes of the cells

We have implemented the function load_mtx to create the anndata object:
you need to specify the paths to the files of each sample as parameters for the function.

```
def load_mtx(mtx_path: str, barcodes_path: str, features_path: str, sample_name: str | None = None) -> ad.AnnData:
    adata = sc.read_mtx(mtx_path).transpose()
    
    barcodes = pd.read_csv(barcodes_path, header=None, sep='\t', names=['barcodes'])
    features = pd.read_csv(features_path, header=None, sep='\t', names=['gene_ids', 'gene_names'])

    adata.obs_names = sample_name + "_" + barcodes['barcodes'] if sample_name is not None else barcodes['barcodes']
    adata.var_names = features['gene_ids']
    adata.var['gene_names'] = features['gene_names'].values
    
    if sample_name is not None:
        adata.obs['sample'] = sample_name

    return adata

```
You can use the function like this:

```
adata_list = []

for sample_name in tqdm(sample_names[:2]):
    sample_dir = os.path.join(data_path, sample_name)

    matrix_path = os.path.join(sample_dir, "matrix.mtx")
    barcodes_path = os.path.join(sample_dir, "barcodes.tsv")
    features_path = os.path.join(sample_dir, "features.tsv")

    single_adata: ad.AnnData = tb.load_mtx(matrix_path, barcodes_path, features_path, sample_name)
    
    # The contents of gene_names are worthless
    single_adata.var.drop(columns=["gene_names"], inplace=True)

    # The dataset contains duplicated gene names
    single_adata.var_names_make_unique()

    adata_list.append(single_adata)
```
You might need to concat the single anndata objects afterwards:

```
adata = ad.concat(adata_list, join="outer")

```

# Generating Metadata

Metadata needs to be annotated following the guidlines we provided in the SIMBA ReadMe: [Prepare data](https://github.com/Mye-InfoBank/SIMBA?tab=readme-ov-file#2-prepare-data).

You can find the guidlines for more refined metadata annotation and the batch annotation [here](https://github.com/Mye-InfoBank/STSM-preprocessing?tab=readme-ov-file#refinement-of-metadata-for-dataset-integration).








